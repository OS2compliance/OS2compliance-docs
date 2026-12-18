---
title: Organisations
layout: default
parent: API
nav_order: 5
---

# Organisations

Base path: `/api/v1/organisations`

Organisation units are identified by a UUID (the fkOrg UUID).

> **NOTICE!** If organisation data is synchronised from FK Organisation
> (OS2sync), units not in the synchronised hierarchy are deactivated by the
> next synchronisation run.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/organisations` | List all organisation units (paged) |
| `GET` | `/api/v1/organisations/{uuid}` | Fetch a single organisation unit |
| `POST` | `/api/v1/organisations` | Create an organisation unit |
| `PUT` | `/api/v1/organisations/{uuid}` | Update an organisation unit |

### List

`GET /api/v1/organisations` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `Organisation`
objects. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/organisations/{uuid}` — `200 OK` · `404 Not Found` ·
`401 Unauthorized`.

### Create

`POST /api/v1/organisations` — `uuid` is generated if left out, `active`
defaults to `true`, and `parentUuid` is left out for a root unit. Returns the
created unit.

`201 Created` · `400 Bad Request` (parent not found) · `409 Conflict` (`uuid`
taken) · `401 Unauthorized`.

### Update

`PUT /api/v1/organisations/{uuid}` — send `name`, `parentUuid` and `active`.
There is no `version` check — concurrent updates are last-write-wins.

`204 No Content` · `400 Bad Request` (parent not found, or it would make the
hierarchy cyclic) · `404 Not Found` · `401 Unauthorized`.

---

## The `Organisation` object

| Field | Type | Notes |
|---|---|---|
| `uuid` | string | The fkOrg UUID of the organisation unit. Create only, generated if left out |
| `name` | string | **Required.** Name of the organisation unit |
| `parentUuid` | string | UUID of the parent unit (empty for the root) |
| `active` | boolean | Whether the unit is currently active. **Required** on update |

### Example — fetch response

```json
{
  "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983",
  "name": "IT-afdelingen",
  "parentUuid": "a1b2c3d4-0000-0000-0000-000000000000",
  "active": true
}
```
