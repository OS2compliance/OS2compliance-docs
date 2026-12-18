---
title: Incidents
layout: default
parent: API
nav_order: 10
---

# Incidents

Base paths: `/api/v1/incidents` and `/api/v1/incident-fields`

An incident (hændelse) is a logged event such as a data breach. Its content is
the answers to a configurable set of questions, the
[incident fields](#incident-fields), which every incident answers.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/incidents` | List all incidents (paged) |
| `GET` | `/api/v1/incidents/{id}` | Fetch a single incident |
| `POST` | `/api/v1/incidents` | Create a new incident |
| `PUT` | `/api/v1/incidents/{id}` | Update an existing incident |
| `DELETE` | `/api/v1/incidents/{id}` | Delete an incident |

### List

`GET /api/v1/incidents` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `Incident`
objects ordered by `id`. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/incidents/{id}` — `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Create

`POST /api/v1/incidents` — body is an `IncidentCreate` object. The incident
gets an entry in `responses` for every current question, and the answers sent
are filled in (see [Answering questions](#answering-questions)). Unless `draft`
is `true`, every question with `obligatoryAnswer` must be answered. Returns the
created incident. `201 Created` · `400 Bad Request` · `401 Unauthorized`.

### Update

`PUT /api/v1/incidents/{id}` — read-modify-write; the `version` must match the
current version ([optimistic locking](api#optimistic-locking-the-version-field)).
Send all answers: questions left out become unanswered. Questions created after
the incident was logged are added to it first, so they can be answered.

Answers to deleted questions have no `fieldId`. They are kept as they are and
cannot be changed — leave them out of the request, as every response sent must
have a `fieldId`.

`204 No Content` · `400 Bad Request` · `404 Not Found` · `401 Unauthorized` ·
`409 Conflict` (version mismatch).

### Delete

`DELETE /api/v1/incidents/{id}` — deletes the incident and its relations.
`204 No Content` · `404 Not Found` · `401 Unauthorized`.

### Answering questions

Each element of `responses` answers one question, identified by `fieldId` (the
`id` of an [incident field](#the-incidentfield-object)). The question's `type`
decides which answer field is used:

| `type` | Answer field | Value |
|---|---|---|
| `TEXT`, `LINK` | `answerText` | string |
| `DATE` | `answerDate` | date |
| `ASSET`, `ASSETS` | `answerElements` | [asset](assets) IDs, as strings |
| `SUPPLIER`, `SUPPLIERS` | `answerElements` | [supplier](suppliers) IDs, as strings |
| `USER`, `USERS` | `answerElements` | [user](users) UUIDs |
| `ORGANIZATION`, `ORGANIZATIONS` | `answerElements` | [organisation unit](organisations) UUIDs |
| `CHOICE_LIST`, `CHOICE_LIST_MULTIPLE` | `answerChoices` | values from the response's `definedList` |

The singular types (`ASSET`, `SUPPLIER`, `USER`, `ORGANIZATION`, `CHOICE_LIST`)
take at most one value; duplicate values are removed.

An incident keeps the `type` a question had when the incident was logged, even
if the question is changed later. Answer according to the `type` and
`definedList` on the incident's own `responses`, not the current incident field.

The assets and suppliers given as answers become [related](relations) to the
incident. Creating or updating an incident sets its relations to exactly these
assets and suppliers, so any other relation of the incident is removed.

`400 Bad Request` is returned when:

- a `fieldId` is unknown, or the same question is answered twice
- an answer uses another answer field than its `type` calls for, or a singular
  type gets more than one value
- an asset, supplier, user or organisation unit is not found, or an asset or
  supplier ID is not a number
- a choice is not in the `definedList`
- the incident is not a draft and an obligatory question is unanswered

---

## The `Incident` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance. Read-only |
| `version` | integer | Optimistic-locking version. **Required** on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `name` | string | **Required.** Name of the incident |
| `draft` | boolean | A draft does not have to answer the obligatory questions. Defaults to `false` |
| `responses` | array of `IncidentResponse` | One per question, ordered like the incident form |

### The `IncidentResponse` object

| Field | Type | Notes |
|---|---|---|
| `fieldId` | integer | **Required** on write. The [question](#the-incidentfield-object) answered. Missing on answers whose question has been deleted |
| `question` | string | Read-only. The question as it was when the incident was logged |
| `type` | enum | Read-only. The type the incident was logged with; values as on `IncidentField` |
| `sortKey` | integer | Read-only. Position in the incident form |
| `obligatoryAnswer` | boolean | Read-only |
| `definedList` | array of string | Read-only. The possible answers of a choice-list question |
| `answerText` | string | |
| `answerDate` | date | |
| `answerElements` | array of string | |
| `answerChoices` | array of string | |

The write payloads are `IncidentCreate` (`name`, `draft`, `responses`) and
`IncidentUpdate` (the same plus `version`). In `responses` only `fieldId` and
the answer fields are read.

### Example — fetch response

```json
{
  "id": 42,
  "version": 2,
  "createdAt": "2026-03-02T09:15:00+01:00",
  "createdBy": "Bruger Brugersen",
  "name": "Bortkommet bærbar computer",
  "draft": false,
  "responses": [
    { "fieldId": 1, "question": "Hvad er sket?", "type": "TEXT", "sortKey": 0, "obligatoryAnswer": true,
      "answerText": "En bærbar computer er glemt i toget" },
    { "fieldId": 2, "question": "Hvornår skete det?", "type": "DATE", "sortKey": 1, "obligatoryAnswer": true,
      "answerDate": "2026-03-01" },
    { "fieldId": 3, "question": "Berørte systemer", "type": "ASSETS", "sortKey": 2, "obligatoryAnswer": false,
      "answerElements": [ "12", "15" ] },
    { "fieldId": 4, "question": "Er personoplysninger berørt?", "type": "CHOICE_LIST", "sortKey": 3, "obligatoryAnswer": false,
      "definedList": [ "Ja", "Nej", "Ved ikke" ], "answerChoices": [ "Ja" ] }
  ]
}
```

---

## Incident fields

Base path: `/api/v1/incident-fields`

The questions every incident answers, in the order of the incident form.
Questions have no `version`, so the last update wins.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/incident-fields` | List all questions |
| `GET` | `/api/v1/incident-fields/{id}` | Fetch a single question |
| `POST` | `/api/v1/incident-fields` | Create a question |
| `PUT` | `/api/v1/incident-fields/{id}` | Update a question |
| `DELETE` | `/api/v1/incident-fields/{id}` | Delete a question |
| `POST` | `/api/v1/incident-fields/{id}/move-up` | Move a question one place up |
| `POST` | `/api/v1/incident-fields/{id}/move-down` | Move a question one place down |

### List

`GET /api/v1/incident-fields` — returns an array of `IncidentField` objects
(not paged), ordered like the incident form. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/incident-fields/{id}` — `200 OK` · `404 Not Found` ·
`401 Unauthorized`.

### Create

`POST /api/v1/incident-fields` — body is an `IncidentFieldWrite` object. The
question is placed last in the form. Incidents created within the last six
months get an unanswered entry for it shortly after; older incidents get it the
next time they are updated through the API. Returns the created question.
`201 Created` · `400 Bad Request` · `401 Unauthorized`.

### Update

`PUT /api/v1/incident-fields/{id}` — replaces the question, so fields left out
are cleared. The order is not changed here; use move-up and move-down.
Incidents already logged keep the question text and type they were logged with,
but get new choices added to their `definedList` (incidents created within the
last six months shortly after, older ones when updated through the API).
`204 No Content` · `400 Bad Request` · `404 Not Found` · `401 Unauthorized`.

### Delete

`DELETE /api/v1/incident-fields/{id}` — incidents keep their answers to the
question, but without a `fieldId`. `204 No Content` · `404 Not Found` ·
`401 Unauthorized`.

### Move up / move down

`POST /api/v1/incident-fields/{id}/move-up` and `.../move-down` — swaps the
question with the one above or below it. Nothing happens if it is already first
or last. `204 No Content` · `404 Not Found` · `401 Unauthorized`.

## The `IncidentField` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance, used as `fieldId` when answering. Read-only |
| `question` | string | **Required.** Max 2048 characters |
| `type` | enum | **Required.** `TEXT`, `DATE`, `ASSET`, `ASSETS`, `USER`, `USERS`, `SUPPLIER`, `SUPPLIERS`, `ORGANIZATION`, `ORGANIZATIONS`, `CHOICE_LIST`, `CHOICE_LIST_MULTIPLE`, `LINK`. See [Answering questions](#answering-questions) |
| `sortKey` | integer | Position in the form. Read-only; use move-up and move-down |
| `indexColumnName` | string | Heading of the column in the incident log that shows the answers. Empty means no column. Max 255 characters |
| `definedList` | array of string | The possible answers. **Required** for `CHOICE_LIST` and `CHOICE_LIST_MULTIPLE`, with at least one value and no blank values; cleared for other types |
| `obligatoryAnswer` | boolean | Must be answered unless the incident is a draft. Defaults to `false` |

The write payload `IncidentFieldWrite` has the same fields except `id` and
`sortKey`. An invalid `definedList` gives `400 Bad Request`.

### Example — create request

```json
{
  "question": "Er personoplysninger berørt?",
  "type": "CHOICE_LIST",
  "indexColumnName": "Personoplysninger",
  "definedList": [ "Ja", "Nej", "Ved ikke" ],
  "obligatoryAnswer": true
}
```
