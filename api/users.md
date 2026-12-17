---
title: Users
layout: default
parent: API
nav_order: 6
---

# Users

Base path: `/api/v1/users`

A user is identified by a UUID (the fkOrg UUID) and also has a human-readable
`userId`. Positions link a user to organisation units.

> **NOTICE!** If organisation data is synchronised from FK Organisation
> (OS2sync), users not in the synchronised hierarchy are deactivated by the
> next synchronisation run.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/users` | List all users (paged) |
| `GET` | `/api/v1/users/{uuid}` | Fetch a single user by UUID |
| `GET` | `/api/v1/users/find?userId=...` | Find a user by their `userId` |
| `POST` | `/api/v1/users` | Create a user |
| `PUT` | `/api/v1/users/{uuid}` | Update a user |
| `GET` | `/api/v1/users/{uuid}/responsibilities` | List what a user is responsible for |
| `POST` | `/api/v1/responsibilities/transfer` | Transfer responsibility from one user to another |

### List

`GET /api/v1/users` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `User` objects.
`200 OK` · `401 Unauthorized`.

### Fetch by UUID

`GET /api/v1/users/{uuid}` — `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Find by userId

`GET /api/v1/users/find?userId={userId}`

Looks up a single user by their `userId` (e.g. `kbp`).

**Query parameters:** `userId` (required).

`200 OK` · `404 Not Found` · `401 Unauthorized`.

### Create

`POST /api/v1/users` — body is a `UserCreate` object. `uuid` is generated if
left out, and `active` defaults to `true`. The `userId` must be unique across
all users, active and inactive. Returns the created user.

`201 Created` · `400 Bad Request` (e.g. a position's organisation unit is not
found or not active) · `409 Conflict` (`uuid` or `userId` taken) ·
`401 Unauthorized`.

### Update

`PUT /api/v1/users/{uuid}` — send the complete entity. The positions sent
replace all existing positions; leaving `positions` out removes them all.
There is no `version` check — concurrent updates are last-write-wins.
Deactivating a user sends the same notification as the synchronisation does.

`204 No Content` · `400 Bad Request` · `404 Not Found` · `409 Conflict`
(`userId` taken) · `401 Unauthorized`.

---

## The `User` object

| Field | Type | Notes |
|---|---|---|
| `uuid` | string | The fkOrg UUID of the user. Create only, generated if left out |
| `userId` | string | **Required.** The user's login id, e.g. `kbp` |
| `name` | string | **Required.** Full name |
| `email` | string | Email address |
| `active` | boolean | Whether the user is active. **Required** on update |
| `positions` | array of `{ ouUuid, name }` | Positions; `ouUuid` (**required**) must be an active [organisation unit](organisations), `name` is the position's title. Max 100 |

When **referencing** a user from another resource (an asset's owner, a
document's responsible user, etc.), only the `uuid` is sent:

```json
{ "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983" }
```

### Example — fetch response

```json
{
  "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983",
  "userId": "kbp",
  "name": "Kaspar Bach Pedersen",
  "email": "eksempel@email.com",
  "active": true,
  "positions": [
    { "ouUuid": "a1b2c3d4-0000-0000-0000-000000000000", "name": "Udvikler" }
  ]
}
```

---

## Responsibilities

### List

`GET /api/v1/users/{uuid}/responsibilities` — the assets, documents, registers,
standard sections, suppliers, tasks and risk assessments the user is
responsible for, which are the kinds whose responsibility can be transferred.
The user may be inactive. Not paged.

An asset where the user is oversight responsible is listed with the role
`OVERSIGHT_RESPONSIBLE`, and appears once per role if the user is also
responsible for it.

`200 OK` · `404 Not Found` · `401 Unauthorized`.

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID of the resource. IDs are unique across all kinds of resources |
| `type` | enum | The kind of resource, as in [relations](relations) |
| `name` | string | |
| `role` | enum | `RESPONSIBLE`, `OVERSIGHT_RESPONSIBLE` |

### Transfer

`POST /api/v1/responsibilities/transfer` — the same transfer as in the user
interface. The user who gives up the responsibility is replaced by the one who
takes it over; nobody else loses it.

| Field | Type | Notes |
|---|---|---|
| `transferFrom` | string | **Required.** UUID of the user who gives up the responsibility. May be inactive |
| `transferTo` | string | **Required.** UUID of the active user who takes it over |
| `relatableIds` | array of integer | Resources to transfer the `RESPONSIBLE` role for |
| `oversightAssetIds` | array of integer | Assets to transfer the `OVERSIGHT_RESPONSIBLE` role for |

If both lists are left out, everything is transferred. If only one is given,
the other transfers nothing, and an empty list transfers nothing.

The response lists what was `transferred` (as in the list above) and what was
`skipped`, each `{ id, role, reason }` — for example resources the user is not
responsible for, or assets whose system owners another API key maintains.

```json
{
  "transferFrom": "f2dad6d3-79a3-426b-986f-ac568d759983",
  "transferTo": "0c6e1d0a-5b7f-4a8e-9a43-2a1f7d1e9b10",
  "relatableIds": [ 12, 34 ]
}
```

`200 OK` · `400 Bad Request` (same user, or a user not found / `transferTo` not
active) · `401 Unauthorized`.
