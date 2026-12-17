---
title: Precautions
layout: default
parent: API
nav_order: 13
---

# Precautions

Base path: `/api/v1/precautions`

A precaution (foranstaltning) is a measure that reduces risks. A precaution is
created on its own and then linked to the threats of a
[risk assessment](risk-assessments) — see
[Set the precautions of a threat](risk-assessments#set-the-precautions-of-a-threat),
which also relates it to the assets of the risk assessment. Other relations,
e.g. directly to an asset, are made through [relations](relations).

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/precautions` | List all precautions (paged) |
| `GET` | `/api/v1/precautions/{id}` | Fetch a single precaution |
| `POST` | `/api/v1/precautions` | Create a new precaution |
| `PUT` | `/api/v1/precautions/{id}` | Update an existing precaution |
| `DELETE` | `/api/v1/precautions/{id}` | Delete a precaution |

### List

`GET /api/v1/precautions` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `Precaution`
objects ordered by `id`. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/precautions/{id}` — `200 OK` · `404 Not Found` ·
`401 Unauthorized`.

### Create

`POST /api/v1/precautions` — body is a `PrecautionCreate` object. Returns the
created precaution. `201 Created` · `400 Bad Request` · `401 Unauthorized`.

### Update

`PUT /api/v1/precautions/{id}` — read-modify-write; the `version` must match
the current version. Send the complete entity back: fields that are left out
are cleared.

> **NOTICE!** `properties` are used by multiple parties — never remove unknown
> properties, and prefix your own properties so they are unique. See
> [custom properties](api#custom-properties).

`204 No Content` · `400 Bad Request` · `404 Not Found` · `401 Unauthorized` ·
`409 Conflict` (version mismatch).

### Delete

`DELETE /api/v1/precautions/{id}` — deletes the precaution and its relations,
so it is no longer linked to any threat or asset. `204 No Content` ·
`404 Not Found` · `401 Unauthorized`.

---

## The `Precaution` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance. Read-only |
| `version` | integer | [Optimistic-locking](api#optimistic-locking-the-version-field) version. **Required** on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `name` | string | **Required** |
| `description` | string | |
| `properties` | array of `{ key, value }` | [Custom properties](api#custom-properties) |

Only `name` is required on create.

### Example — fetch response

```json
{
  "id": 1,
  "version": 1,
  "createdAt": "2023-09-27T11:20:17+02:00",
  "createdBy": "Bruger Brugersen",
  "name": "Adgangskontrol til serverrum",
  "description": "Kun driftspersonale har adgang til serverrummet",
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ]
}
```
