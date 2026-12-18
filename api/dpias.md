---
title: DPIAs
layout: default
parent: API
nav_order: 9
---

# DPIAs

Base path: `/api/v1/dpias`

A DPIA is a data protection impact assessment (*konsekvensanalyse*) of one or
more [assets](assets). An internal DPIA is filled in in OS2compliance and has a
[screening](#screening) and [sections](#sections), which are separate
sub-resources under `/api/v1/dpias/{id}`. An external DPIA only links to an
analysis made elsewhere. The questions of the sections come from the
[DPIA template](#dpia-template), which all DPIAs share.

Fields that refer to a choice list take the `identifier` of a value in that
list — see [Choice lists](choice-lists).

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/dpias` | List all DPIAs (paged) |
| `GET` | `/api/v1/dpias/{id}` | Fetch a single DPIA |
| `POST` | `/api/v1/dpias` | Create a new DPIA |
| `PUT` | `/api/v1/dpias/{id}` | Update an existing DPIA |
| `DELETE` | `/api/v1/dpias/{id}` | Delete a DPIA |

### List

`GET /api/v1/dpias` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `Dpia` objects
ordered by `id`. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/dpias/{id}` — `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Create

`POST /api/v1/dpias` — body is a `DpiaCreate` object. Returns the created DPIA.

Sending an `externalLink` creates an external DPIA; the type cannot be changed
afterwards. An internal DPIA gets an empty screening, and answers are
pre-filled for the template questions that have an answer template, using the
data processing of the given assets. Without a `name`, one is generated from
the assets.

`201 Created` · `400 Bad Request` (unknown asset, user, organisation unit, tag
or risk assessment, invalid quality-check identifier, property without key or
value) · `401 Unauthorized`.

### Update

`PUT /api/v1/dpias/{id}` — read-modify-write; the `version` must match the
current version. Send the complete entity back: fields and lists that are left
out are cleared, and `name` is required. `externalLink` can only be set on an
external DPIA. The screening and sections are updated through their own
resources.

> **NOTICE!** `properties` are used by multiple parties — never remove unknown
> properties, and prefix your own properties so they are unique. See
> [custom properties](api#custom-properties).

`204 No Content` · `400 Bad Request` (as for create; missing `name`;
`externalLink` on an internal DPIA) · `404 Not Found` · `401 Unauthorized` ·
`409 Conflict` (version mismatch).

### Delete

`DELETE /api/v1/dpias/{id}` — also deletes the DPIA's sections, screening and
relations. `204 No Content` · `404 Not Found` · `401 Unauthorized`.

---

## The `Dpia` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance. Read-only |
| `version` | integer | [Optimistic-locking](api#optimistic-locking-the-version-field) version. **Required** on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `name` | string | **Required** on update. Generated from the assets when left out on create |
| `fromExternalSource` | boolean | Read-only. `true` for an external DPIA, which has no screening and no sections |
| `externalLink` | string | Link to the external analysis. Sending it on create makes the DPIA external |
| `assets` | array of `{ id, name }` | The [assets](assets) the DPIA covers. On write, send `{ "id": ... }` |
| `responsibleUser` | [User](users#the-user-object) | On write, send `{ "uuid": "..." }` |
| `responsibleOu` | [Organisation](organisations#the-organisation-object) | Responsible organisation unit. On write, send `{ "uuid": "..." }` |
| `userUpdatedDate` | date | The date the information was last updated by a user |
| `comment` | string | |
| `conclusion` | string | The conclusion of the DPIA |
| `qualityChecks` | array of string | Quality checks that have been made. Choice list `dpia-quality-checklist` |
| `checkedThreatAssessmentIds` | array of integer | IDs of the [risk assessments](risk-assessments) the DPIA has taken into account |
| `nextRevision` | date | Read-only. Follows the deadline of the DPIA's revision control |
| `revisionInterval` | enum | Read-only. `NONE`, `YEARLY`, `EVERY_SECOND_YEAR`, `EVERY_THIRD_YEAR`, `EVERY_FOURTH_YEAR` |
| `screeningConclusion` | enum | Read-only. `RED`, `YELLOW`, `GREEN`, `GREY` — see [screening](#screening). Omitted for external DPIAs |
| `tags` | array of `{ id, value }` | [Tags](tags). On write, send `{ "id": ... }` |
| `properties` | array of `{ key, value }` | [Custom properties](api#custom-properties) |

No fields are required on create.

### Example — fetch response

```json
{
  "id": 1,
  "version": 2,
  "createdAt": "2023-09-27T11:20:17+02:00",
  "createdBy": "Bruger Brugersen",
  "name": "Konsekvensanalyse for OS2compliance",
  "fromExternalSource": false,
  "assets": [ { "id": 1, "name": "OS2compliance" } ],
  "responsibleUser": { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983", "userId": "kbp", "name": "Kaspar Bach Pedersen", "email": "eksempel@email.com" },
  "userUpdatedDate": "2026-12-31",
  "conclusion": "Behandlingen kan gennemføres med de beskrevne foranstaltninger",
  "qualityChecks": [ "dpia-described", "dpia-clear-language" ],
  "checkedThreatAssessmentIds": [ 4 ],
  "screeningConclusion": "YELLOW",
  "tags": [ { "id": 3, "value": "GDPR" } ],
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ]
}
```

---

## Screening

Base path: `/api/v1/dpias/{id}/screening`

The screening decides whether a full DPIA is needed. It is a fixed set of
questions, each answered with one of its possible answers. External DPIAs have
no screening, so both endpoints answer `404 Not Found` for them.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/dpias/{id}/screening` | Fetch the screening of a DPIA |
| `PUT` | `/api/v1/dpias/{id}/screening` | Replace the screening answers of a DPIA |

### Fetch

`GET /api/v1/dpias/{id}/screening` — every screening question with its
possible answers and the answer given, plus the conclusion. `200 OK` ·
`404 Not Found` · `401 Unauthorized`.

### Update

`PUT /api/v1/dpias/{id}/screening` — replaces the answers: questions that are
left out or sent with an empty `answer` become unanswered. Only
`choiceIdentifier` and `answer` are read. The conclusion is recalculated.
There is no `version`, so the last update wins.

`204 No Content` · `400 Bad Request` (unknown question, question sent twice,
answer not among its possible answers) · `404 Not Found` · `401 Unauthorized`.

### The `DpiaScreening` object

| Field | Type | Notes |
|---|---|---|
| `conclusion` | enum | Read-only. `GREY` when nothing is answered, otherwise `GREEN`, `YELLOW` or `RED` |
| `answers` | array of `DpiaScreeningAnswer` | One per screening question |

The conclusion is calculated like in the user interface: answers that indicate
a risk in one category give `YELLOW`, in more than one category `RED`, and
some questions give `RED` on their own.

A `DpiaScreeningAnswer`:

| Field | Type | Notes |
|---|---|---|
| `choiceIdentifier` | string | **Required.** Identifier of the screening question, e.g. `dpia-1` |
| `question` | string | Read-only |
| `category` | string | Read-only. Category of the question |
| `possibleAnswers` | array of `{ identifier, name }` | Read-only |
| `answer` | string | Identifier of the chosen answer, one of `possibleAnswers`. Empty or omitted when unanswered |

### Example — update request

```json
{
  "answers": [
    { "choiceIdentifier": "dpia-1", "answer": "dpia-yes" },
    { "choiceIdentifier": "dpia-2", "answer": "dpia-no" }
  ]
}
```

---

## Sections

Base path: `/api/v1/dpias/{id}/sections`

Every section of the [DPIA template](#dpia-template) with the DPIA's answers to
its questions. `sectionId` and `questionId` are the IDs of the template section
and question. External DPIAs have no sections, so all endpoints answer
`404 Not Found` for them.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/dpias/{id}/sections` | Fetch all sections of a DPIA |
| `PUT` | `/api/v1/dpias/{id}/sections` | Replace all sections of a DPIA |
| `GET` | `/api/v1/dpias/{id}/sections/{sectionId}` | Fetch one section of a DPIA |
| `PUT` | `/api/v1/dpias/{id}/sections/{sectionId}` | Replace one section of a DPIA |

There is no `version`, so the last update wins. `response` is HTML and is
cleaned to XHTML when saved, so what is read back can differ from what was
sent. An empty `response` removes the answer.

### Fetch all

`GET /api/v1/dpias/{id}/sections` — the sections ordered like the DPIA form,
each with all its questions. `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Replace all

`PUT /api/v1/dpias/{id}/sections` — body is `{ "sections": [ ... ] }`. Every
section sent needs `sectionId` and `selected`. A section that is left out is
deselected and its answers emptied, and within a section that is sent, an
answer that is left out is emptied — so an empty list empties the whole DPIA.

`204 No Content` · `400 Bad Request` (missing `sectionId` or `selected`,
unknown section, section sent twice, question not in the section or sent
twice) · `404 Not Found` · `401 Unauthorized`.

### Fetch one

`GET /api/v1/dpias/{id}/sections/{sectionId}` — `200 OK` · `404 Not Found`
(DPIA or section) · `401 Unauthorized`.

### Replace one

`PUT /api/v1/dpias/{id}/sections/{sectionId}` — body is a `DpiaSection`.
`selected` is required, and an answer that is left out is emptied. The other
sections are not touched. `sectionId` can be left out of the body; if sent, it
must match the path.

`204 No Content` · `400 Bad Request` (missing `selected`, `sectionId` differs
from the path, question not in the section or sent twice) · `404 Not Found`
(DPIA or section) · `401 Unauthorized`.

### The `DpiaSection` object

| Field | Type | Notes |
|---|---|---|
| `sectionId` | integer | ID of the template section. **Required** in the list of sections |
| `heading` | string | Read-only |
| `explainer` | string | Read-only |
| `canOptOut` | boolean | Read-only. Whether the section can be left out of the DPIA |
| `selected` | boolean | **Required** on update. Whether the section is part of the DPIA |
| `answers` | array of `DpiaAnswer` | See below |

A `DpiaAnswer`:

| Field | Type | Notes |
|---|---|---|
| `questionId` | integer | **Required.** ID of the template question |
| `question` | string | Read-only |
| `instructions` | string | Read-only |
| `response` | string | The answer as HTML |

### Example — replace one section

`PUT /api/v1/dpias/1/sections/2`

```json
{
  "selected": true,
  "answers": [
    { "questionId": 7, "response": "<p>Formålet er sagsbehandling af byggesager.</p>" }
  ]
}
```

---

## DPIA template

Base path: `/api/v1/dpia-template`

The sections and questions every internal DPIA is answered against. The
sections come with OS2compliance: they can be reordered and, where allowed,
opted out of, but not created or deleted. Questions can be created, changed,
moved and deleted. Questions have no `version`, so the last update wins.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/dpia-template/sections` | List the sections with their questions |
| `PUT` | `/api/v1/dpia-template/sections/{sectionId}/opt-out` | Opt out of a section, or opt in again |
| `POST` | `/api/v1/dpia-template/sections/{sectionId}/move-up` | Move a section up |
| `POST` | `/api/v1/dpia-template/sections/{sectionId}/move-down` | Move a section down |
| `POST` | `/api/v1/dpia-template/sections/{sectionId}/questions` | Create a question in a section |
| `PUT` | `/api/v1/dpia-template/questions/{questionId}` | Update a question |
| `DELETE` | `/api/v1/dpia-template/questions/{questionId}` | Delete a question |
| `POST` | `/api/v1/dpia-template/questions/{questionId}/move-up` | Move a question up |
| `POST` | `/api/v1/dpia-template/questions/{questionId}/move-down` | Move a question down |

### List sections

`GET /api/v1/dpia-template/sections` — an array (not paged) of
`DpiaTemplateSection` objects ordered like a DPIA. `200 OK` ·
`401 Unauthorized`.

### Opt out

`PUT /api/v1/dpia-template/sections/{sectionId}/opt-out` — body is
`{ "hasOptedOut": true }` or `false`. Only sections with `canOptOut` can be set
to `true`; opting in again is always possible. `204 No Content` ·
`400 Bad Request` (the section cannot be opted out of, or `hasOptedOut` is
missing) · `404 Not Found` · `401 Unauthorized`.

### Move a section

`POST /api/v1/dpia-template/sections/{sectionId}/move-up` and `.../move-down`
— no body. Swaps places with the section above or below; nothing happens if it
is already first or last. `204 No Content` · `404 Not Found` ·
`401 Unauthorized`.

### Create a question

`POST /api/v1/dpia-template/sections/{sectionId}/questions` — body is a
`DpiaTemplateQuestionWrite` object. The question is placed last in the section,
and existing DPIAs get it too. Returns the created `DpiaTemplateQuestion`.
`201 Created` · `400 Bad Request` (`question` missing or longer than 255
characters) · `404 Not Found` (section) · `401 Unauthorized`.

### Update a question

`PUT /api/v1/dpia-template/questions/{questionId}` — body is a
`DpiaTemplateQuestionWrite` object. Replaces `question` and `instructions`, so
instructions that are left out are cleared. A `sectionId` moves the question
last in that section. `answerTemplate` cannot be changed. `204 No Content` ·
`400 Bad Request` (`question` missing or too long, the section to move to does
not exist) · `404 Not Found` (question) · `401 Unauthorized`.

### Delete a question

`DELETE /api/v1/dpia-template/questions/{questionId}` — the question is only
marked as deleted, because DPIAs that have answered it still refer to it. It is
no longer returned by the template or by a DPIA's sections, and later calls on
it answer `404 Not Found`. `204 No Content` · `404 Not Found` ·
`401 Unauthorized`.

### Move a question

`POST /api/v1/dpia-template/questions/{questionId}/move-up` and
`.../move-down` — no body. Swaps places with the question above or below in the
same section; nothing happens if it is already first or last.
`204 No Content` · `404 Not Found` · `401 Unauthorized`.

### The `DpiaTemplateSection` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | Read-only. Used as `sectionId` on a DPIA |
| `sortKey` | integer | Read-only. Order in the template |
| `identifier` | string | Read-only |
| `heading` | string | Read-only |
| `explainer` | string | Read-only |
| `canOptOut` | boolean | Read-only. Whether the organisation can opt out of the section |
| `hasOptedOut` | boolean | Read-only. Whether the organisation has opted out. Changed through `opt-out` |
| `questions` | array of `DpiaTemplateQuestion` | Read-only. The questions that have not been deleted, in order |

### The `DpiaTemplateQuestion` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | Read-only. Used as `questionId` on a DPIA |
| `sortKey` | integer | Read-only. Order in the section |
| `question` | string | **Required** on write. Max 255 characters |
| `instructions` | string | Instructions for answering, as HTML. Cleaned to XHTML when saved |
| `answerTemplate` | string | Read-only. The text the answer of a new DPIA starts with. Comes with OS2compliance |
| `sectionId` | integer | Write only, on update. Moves the question last in that section |

### Example — list sections response

```json
[
  {
    "id": 1,
    "sortKey": 0,
    "identifier": "scope",
    "heading": "Resume og scope",
    "canOptOut": false,
    "hasOptedOut": false,
    "questions": [
      { "id": 1, "sortKey": 0, "question": "Resume", "instructions": "Skriv et kort resume af konsekvensanalysen." }
    ]
  }
]
```
