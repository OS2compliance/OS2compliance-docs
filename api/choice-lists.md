---
title: Choice lists
layout: default
parent: API
nav_order: 18
---

# Choice lists

Base path: `/api/v1/choice-lists`

A choice list (valgliste) is a list of values users pick from, such as asset
types, document types and register statuses. Other resources refer to a value
by its `identifier`. The lists themselves belong to OS2compliance and cannot be
created, changed or deleted; the values of customizable lists can.

## Finding a valid identifier

Fields such as an asset's `assetType` or a document's `documentTypeIdentifier`
take the `identifier` of a value in a specific list. Fetch that list and use
the `identifier` of the value you want:

```
GET /api/v1/choice-lists/asset-type
```

An unknown identifier is rejected with `400 Bad Request` by the resource you
send it to. Store identifiers, not captions: a caption can be renamed, an
identifier never changes.

Most fields refer to a value as an object — `{ "identifier": "...", "name": "..." }`
on read, where `name` is the caption, and `{ "identifier": "..." }` on write.
Some — `documentTypeIdentifier`, `gdprChoices`, `qualityChecks` and the
data-processing fields — take the identifier as a plain string.

| List identifier | Customizable | Used by |
|---|---|---|
| `asset-type` | Yes | [Assets](assets) `assetType` |
| `asset-category` | Yes | [Assets](assets) `assetCategory`, which refers to a value by name — see the assets page |
| `supervision-model` | Yes | [Assets](assets) `supervisoryModel` and oversight `supervisionModel` |
| `document-type` | Yes | [Documents](documents) v2 `documentTypeIdentifier` |
| `register-status` | Yes | [Registers](registers) `status` |
| `record-of-processing-activity-regarding` | Yes | [Registers](registers) `registerRegarding` |
| `register-gdpr`, `register-gdpr-p6`, `register-gdpr-p7` | No | [Registers](registers) `gdprChoices` |
| `organisation-assessment-columns` | Yes | [Registers](registers) consequence assessment `organisationColumns[].identifier` |
| `dp-access-who-list` | Yes | [Registers](registers) data processing `accessWhoIdentifiers` |
| `dp-access-count-list` | Yes | [Registers](registers) data processing `accessCountIdentifier` |
| `dp-count-processing-list` | Yes | [Registers](registers) data processing `personCountIdentifier` |
| `dp-person-storage-duration-list` | Yes | [Registers](registers) data processing `storageTimeIdentifiers` |
| `dp-categories-list` | Yes | [Registers](registers) data processing `personCategories[].categoryIdentifier` |
| `dp-person-categories-list`, `dp-person-categories-sensitive-list` | Yes | [Registers](registers) data processing `personCategories[].informationIdentifiers` |
| `dp-receiver-list` | Yes | [Registers](registers) data processing `personCategories[].receivers[].identifier` |
| `control-result` | Yes | [Tasks](tasks) completion `result` |
| `task-description-template` | Yes | [Tasks](tasks) `descriptionTemplate` |
| `dpia-quality-checklist` | No | [DPIAs](dpias) `qualityChecks` |

All other lists are fixed. The `customizable` field of a list is authoritative.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/choice-lists` | List all choice lists (paged) |
| `GET` | `/api/v1/choice-lists/{identifier}` | Fetch a list with its values |
| `GET` | `/api/v1/choice-lists/{identifier}/values/{valueId}` | Fetch a single value |
| `POST` | `/api/v1/choice-lists/{identifier}/values` | Add a value to a customizable list |
| `PUT` | `/api/v1/choice-lists/{identifier}/values/{valueId}` | Update a value |
| `DELETE` | `/api/v1/choice-lists/{identifier}/values/{valueId}` | Delete a value |

`{identifier}` is the list's identifier; `{valueId}` is the value's numeric
`id`, not its identifier.

### List

`GET /api/v1/choice-lists` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `ChoiceList`
objects without their values. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/choice-lists/{identifier}` — the list with its values, ordered by
identifier. `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Fetch a value

`GET /api/v1/choice-lists/{identifier}/values/{valueId}` — `200 OK` ·
`404 Not Found` · `401 Unauthorized`.

### Create a value

`POST /api/v1/choice-lists/{identifier}/values` — body is a `ChoiceListValue`
object. Leave `identifier` out to have one generated (the list's identifier,
`-` and a random UUID). Identifiers are unique across all lists. Returns the
created value. `201 Created` · `400 Bad Request` (also when the list is not
customizable) · `404 Not Found` · `409 Conflict` (the identifier exists) ·
`401 Unauthorized`.

### Update a value

`PUT /api/v1/choice-lists/{identifier}/values/{valueId}` — replaces `caption`
and `description`; a `description` left out is cleared. Every value in a
customizable list can be renamed, including the ones that come with
OS2compliance. The identifier cannot be changed: leave it out or send it
unchanged. Values have no `version`, so the last update wins.
`204 No Content` · `400 Bad Request` (the list is not customizable, or the
identifier differs) · `404 Not Found` · `401 Unauthorized`.

### Delete a value

`DELETE /api/v1/choice-lists/{identifier}/values/{valueId}` — only values with
`editable: true` in customizable lists can be deleted. A value in use is
refused with `409`, but only where the database links to the value (e.g. an
asset's type or a document's type). Values referred to only by identifier —
such as the data-processing choices of a register — are not detected, so make
sure a value is unused before deleting it. `204 No Content` ·
`400 Bad Request` (the list is not customizable, or the value is not editable) ·
`404 Not Found` · `409 Conflict` (in use) · `401 Unauthorized`.

---

## The `ChoiceList` object

| Field | Type | Notes |
|---|---|---|
| `identifier` | string | Read-only. Used in paths and in the table above |
| `name` | string | Read-only |
| `multiSelect` | boolean | Read-only. Whether more than one value can be chosen |
| `customizable` | boolean | Read-only. Whether values can be added and renamed |
| `values` | array of `ChoiceListValue` | Read-only. Only included when fetching a single list |

## The `ChoiceListValue` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance, used in paths. Read-only |
| `identifier` | string | What other resources refer to. Letters, digits, `.`, `_` and `-`, at most 255 characters. Optional on create; cannot be changed |
| `caption` | string | **Required.** The text shown to users |
| `description` | string | |
| `editable` | boolean | Read-only. Whether the value can be deleted. Always `true` for values created through the API |
| `childListIdentifier` | string | Read-only. A list of sub-choices, used by some built-in values |
| `limitLower` | integer | Read-only. Used by some built-in values |
| `limitUpper` | integer | Read-only. Used by some built-in values |

### Example — fetch a list

```json
{
  "identifier": "document-type",
  "name": "Dokumenttype",
  "multiSelect": false,
  "customizable": true,
  "values": [
    { "id": 41, "identifier": "document-type-contract-123456", "caption": "Kontrakt", "editable": false },
    { "id": 87, "identifier": "document-type-policy", "caption": "Politik", "description": "Overordnede politikker", "editable": true }
  ]
}
```

### Example — create a value

```json
{
  "identifier": "document-type-policy",
  "caption": "Politik",
  "description": "Overordnede politikker"
}
```
