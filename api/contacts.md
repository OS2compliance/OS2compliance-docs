---
title: Contacts
layout: default
parent: API
nav_order: 12
---

# Contacts

Base path: `/api/v1/contacts`

A contact person (kontaktperson) with name, role, phone and e-mail. A contact
person is created on its own; relate it to a [supplier](suppliers) or another
resource with [relations](relations) — OS2compliance shows a supplier's related
contact persons on the supplier.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/contacts` | List all contact persons (paged) |
| `GET` | `/api/v1/contacts/{id}` | Fetch a single contact person |
| `POST` | `/api/v1/contacts` | Create a new contact person |
| `PUT` | `/api/v1/contacts/{id}` | Update an existing contact person |
| `DELETE` | `/api/v1/contacts/{id}` | Delete a contact person |

### List

`GET /api/v1/contacts` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `Contact`
objects ordered by `id`. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/contacts/{id}` — `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Create

`POST /api/v1/contacts` — body is a `ContactCreate` object. Returns the created
contact person. `201 Created` · `400 Bad Request` · `401 Unauthorized`.

### Update

`PUT /api/v1/contacts/{id}` — read-modify-write; the `version` must match the
current version ([optimistic locking](api#optimistic-locking-the-version-field)).
Send the complete entity back; fields left out are cleared.

> **NOTICE!** `properties` are used by multiple parties — never remove unknown
> properties, and prefix your own properties so they are unique. See
> [custom properties](api#custom-properties).

`204 No Content` · `400 Bad Request` · `404 Not Found` · `401 Unauthorized` ·
`409 Conflict` (version mismatch).

### Delete

`DELETE /api/v1/contacts/{id}` — deletes the contact person and its relations.
`204 No Content` · `404 Not Found` · `401 Unauthorized`.

---

## The `Contact` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance. Read-only |
| `version` | integer | Optimistic-locking version. **Required** on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `name` | string | **Required.** Name of the contact person |
| `role` | string | The contact person's role |
| `phone` | string | |
| `mail` | string | E-mail address |
| `properties` | array of `{ key, value }` | [Custom properties](api#custom-properties). Each needs a key and a value, otherwise `400 Bad Request` |

The write payloads are `ContactCreate` and `ContactUpdate` (the same plus
`version`). Only `name` is required.

### Example — fetch response

```json
{
  "id": 7,
  "version": 1,
  "createdAt": "2026-03-02T09:15:00+01:00",
  "createdBy": "Bruger Brugersen",
  "name": "Anne Andersen",
  "role": "Driftsansvarlig",
  "phone": "12345678",
  "mail": "anne.andersen@example.com",
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ]
}
```
