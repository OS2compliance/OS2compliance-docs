---
title: Tags
layout: default
parent: API
nav_order: 17
---

# Tags

Base path: `/api/v1/tags`

A tag is a coloured label that can be put on tasks, registers, documents and
other resources. This resource maintains the tags themselves; through the API a
tag is put on a [task](tasks), [register](registers),
[risk assessment](risk-assessments) or [DPIA](dpias) with that resource's
`tags` field — see [tag references](#tag-references).

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/tags` | List all tags (paged) |
| `GET` | `/api/v1/tags/{id}` | Fetch a single tag |
| `POST` | `/api/v1/tags` | Create a new tag |
| `PUT` | `/api/v1/tags/{id}` | Update an existing tag |
| `DELETE` | `/api/v1/tags/{id}` | Delete a tag |

### List

`GET /api/v1/tags` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `Tag` objects
ordered by `id`. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/tags/{id}` — `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Create

`POST /api/v1/tags` — body is a `Tag` object. Returns the created tag.
`201 Created` · `400 Bad Request` · `409 Conflict` (a tag with the `value`
exists) · `401 Unauthorized`.

### Update

`PUT /api/v1/tags/{id}` — replaces the tag: a `color` left out becomes `GREY`
and a `yearWheel` left out becomes `false`. Tags have no `version`, so the last
update wins. `204 No Content` · `400 Bad Request` · `404 Not Found` ·
`409 Conflict` (another tag has the `value`) · `401 Unauthorized`.

### Delete

`DELETE /api/v1/tags/{id}` — deletes the tag and removes it from everything
that has it. This cannot be undone. `204 No Content` · `404 Not Found` ·
`401 Unauthorized`.

---

## The `Tag` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance. Read-only |
| `value` | string | **Required.** The text of the tag. Must be unique |
| `color` | enum | `GREY`, `BLUE`, `INDIGO`, `PURPLE`, `PINK`, `RED`, `ORANGE`, `YELLOW`, `GREEN`, `TEAL`, `CYAN`, `WHITE`, `BLACK`. Defaults to `GREY` |
| `colorHexCode` | string | Read-only. The colour as a hex code, e.g. `#0d6efd` |
| `yearWheel` | boolean | Whether the tag is shown in the year wheel. Defaults to `false` |

### Example — fetch response

```json
{
  "id": 3,
  "value": "GDPR",
  "color": "BLUE",
  "colorHexCode": "#0d6efd",
  "yearWheel": true
}
```

---

## Tag references

Resources that carry tags list them in a `tags` array of short objects. On
read each is `{ "id": 3, "value": "GDPR" }`; on write send only the `id`:

```json
"tags": [ { "id": 3 } ]
```

The array replaces the resource's tags. An unknown `id` is rejected with
`400 Bad Request` by the resource you send it to.
