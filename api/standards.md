---
title: Standards
layout: default
parent: API
nav_order: 15
---

# Standards

Base path: `/api/v1/standards`

A standard (standard) is a set of requirements such as ISO 27001, NSIS or a
standard the organisation has made itself. It consists of groups, each holding
sections (krav), and for every section the organisation records how it lives up
to it.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/standards` | List all standards |
| `GET` | `/api/v1/standards/{identifier}` | Fetch a standard with its groups and sections |
| `POST` | `/api/v1/standards` | Create a standard |
| `PUT` | `/api/v1/standards/{identifier}` | Rename a standard |
| `DELETE` | `/api/v1/standards/{identifier}` | Delete an empty standard |
| `GET` | `/api/v1/standards/{identifier}/sections/{sectionIdentifier}` | Fetch a group or section |
| `PUT` | `/api/v1/standards/{identifier}/sections/{sectionIdentifier}` | Update how the organisation lives up to a section |
| `PUT` | `/api/v1/standards/{identifier}/sections/{sectionIdentifier}/text` | Change the text of a section |

Groups are created, changed and deleted, and sections created, deleted and
reordered, through the [structure](#structure) endpoints.

### Which standards can be changed

Renaming, deleting, changing the text of a section and every
[structure](#structure) endpoint only work on standards with
`supporting: true`; other standards answer `400 Bad Request`. Standards created
through the API or the user interface are always `supporting`. Updating how the
organisation lives up to a section works on every standard.

### List

`GET /api/v1/standards` — all standards ordered by name, without their
sections. Not paged: the response is a plain array. `200 OK` ·
`401 Unauthorized`.

### Fetch

`GET /api/v1/standards/{identifier}` — the standard with all its groups and
sections in `sections`: one flat list ordered like the standard, each group
followed by its sections. Use `parentIdentifier` to rebuild the tree.
`200 OK` · `404 Not Found` · `401 Unauthorized`.

### Create

`POST /api/v1/standards` — body `{ "identifier": "...", "name": "..." }`, both
**required**. The standard is created with no groups. `201 Created` — the
`Standard` · `400 Bad Request` · `409 Conflict` (the identifier exists) ·
`401 Unauthorized`.

### Rename

`PUT /api/v1/standards/{identifier}` — body `{ "name": "..." }` (**required**).
Standards have no `version`, so the last update wins. `204 No Content` ·
`400 Bad Request` · `404 Not Found` · `401 Unauthorized`.

### Delete

`DELETE /api/v1/standards/{identifier}` — only a standard without groups can be
deleted; delete its sections and groups first. `204 No Content` ·
`400 Bad Request` · `404 Not Found` · `409 Conflict` (still has groups) ·
`401 Unauthorized`.

### Fetch a section

`GET /api/v1/standards/{identifier}/sections/{sectionIdentifier}` — a group or a
section. `200 OK` — a `StandardSection` · `404 Not Found` (also when the section
belongs to another standard) · `401 Unauthorized`.

### Update a section

`PUT /api/v1/standards/{identifier}/sections/{sectionIdentifier}` —
read-modify-write; the `version` must match the current version. Send the
complete entity back: `status` and `selected` are required, and any other field
left out is cleared. The number and text of the section are not changed here.

> **NOTICE!** `properties` are used by multiple parties — never remove unknown
> properties, and prefix your own properties so they are unique. See
> [custom properties](api#custom-properties).

Entries without a `version` are headings — such as groups created through the
API — and cannot be updated.

`204 No Content` · `400 Bad Request` (a heading, unknown responsible user, or a
property without key or value) · `404 Not Found` · `401 Unauthorized` ·
`409 Conflict` (version mismatch).

### Change the text of a section

`PUT /api/v1/standards/{identifier}/sections/{sectionIdentifier}/text` — body
`{ "text": "..." }`, **required**, at most 200 characters. The section's `name`
follows the new text. The text of a group is changed by
[updating the group](#update-a-group). `204 No Content` · `400 Bad Request`
(also for a group) · `404 Not Found` · `401 Unauthorized`.

---

## The `Standard` object

| Field | Type | Notes |
|---|---|---|
| `identifier` | string | **Required** on create. Letters, digits, `_`, `.` and `-`. Cannot be changed |
| `name` | string | **Required** |
| `supporting` | boolean | Read-only. Whether the standard can be changed through the API — see [above](#which-standards-can-be-changed) |
| `sections` | array of [`StandardSection`](#the-standardsection-object) | Read-only. Only included when fetching a single standard |

## The `StandardSection` object

A group or a section of a standard. Groups made by the organisation are only
headings: they have the fields up to `sortKey` and none of the rest.

| Field | Type | Notes |
|---|---|---|
| `identifier` | string | Read-only. Used in paths. Unchanged when the section is renumbered |
| `parentIdentifier` | string | Read-only. The group it belongs to; left out at the top level |
| `number` | string | Read-only. The number in the standard, e.g. `1.3` |
| `text` | string | Read-only. Change it with [change the text](#change-the-text-of-a-section) |
| `securityLevel` | string | Read-only. Used by some of the standards that come with OS2compliance |
| `sortKey` | integer | Read-only. Order among the sections of its group |
| `id` | integer | ID in OS2compliance. Read-only |
| `version` | integer | [Optimistic-locking](api#optimistic-locking-the-version-field) version. **Required** on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `name` | string | Read-only. Number and text, as shown in lists and relations |
| `status` | enum | **Required** on update. `READY`, `IN_PROGRESS`, `NOT_STARTED`, `NOT_RELEVANT` |
| `selected` | boolean | **Required** on update. Whether the section applies to the organisation. Sections not selected are left out of the progress |
| `responsibleUser` | [User](users#the-user-object) | On write, send `{ "uuid": "..." }`. Left out means nobody |
| `reason` | string | Reason for the status, e.g. why the section is not relevant |
| `description` | string | How the organisation lives up to the section |
| `nsisPractice` | string | Used by the NSIS standard |
| `nsisSmart` | string | Used by the NSIS standard |
| `properties` | array of `{ key, value }` | [Custom properties](api#custom-properties) |

On update, send `version`, `status`, `selected`, `responsibleUser`, `reason`,
`description`, `nsisPractice`, `nsisSmart` and `properties`; the read-only
fields are ignored.

### Example — fetch a standard

```json
{
  "identifier": "egen-standard",
  "name": "Egen sikkerhedsstandard",
  "supporting": true,
  "sections": [
    {
      "identifier": "egen-standard_1",
      "number": "1",
      "text": "Adgangsstyring",
      "sortKey": 1
    },
    {
      "identifier": "egen-standard_1.1",
      "parentIdentifier": "egen-standard_1",
      "number": "1.1",
      "text": "Brugeradgange gennemgås årligt",
      "sortKey": 11,
      "id": 1,
      "version": 3,
      "createdAt": "2023-09-27T11:20:17+02:00",
      "createdBy": "Bruger Brugersen",
      "name": "1.1 Brugeradgange gennemgås årligt",
      "status": "IN_PROGRESS",
      "selected": true,
      "responsibleUser": { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983", "userId": "bbr", "name": "Bruger Brugersen", "email": "bruger@example.com" },
      "description": "Adgange gennemgås hvert år i januar",
      "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ]
    }
  ]
}
```

### Example — update a section

```json
{
  "version": 3,
  "status": "READY",
  "selected": true,
  "responsibleUser": { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983" },
  "description": "Adgange gennemgås hvert år i januar",
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ]
}
```

---

## Structure

Base path: `/api/v1/standards/{identifier}`

The groups and sections of a standard. Only for `supporting` standards — see
[which standards can be changed](#which-standards-can-be-changed). Every
endpoint answers `400 Bad Request` for a standard that is not `supporting` and
`404 Not Found` when the standard, group or section is not found in it.

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v1/standards/{identifier}/groups` | Create a group |
| `PUT` | `/api/v1/standards/{identifier}/groups/{groupIdentifier}` | Update a group |
| `DELETE` | `/api/v1/standards/{identifier}/groups/{groupIdentifier}` | Delete an empty group |
| `POST` | `/api/v1/standards/{identifier}/groups/{groupIdentifier}/sections` | Create a section in a group |
| `POST` | `/api/v1/standards/{identifier}/groups/{groupIdentifier}/sections/reorder` | Reorder the sections of a group |
| `DELETE` | `/api/v1/standards/{identifier}/sections/{sectionIdentifier}` | Delete a section |

### Create a group

`POST /api/v1/standards/{identifier}/groups` — body is a `StandardGroupWrite`
object. The group's identifier is the standard's identifier in lower case, `_`
and the number, e.g. `egen-standard_1`. Returns the group as a
`StandardSection` heading. `201 Created` · `400 Bad Request` · `404 Not Found` ·
`409 Conflict` (another group has the number, or the identifier is taken) ·
`401 Unauthorized`.

### Update a group

`PUT /api/v1/standards/{identifier}/groups/{groupIdentifier}` — body is a
`StandardGroupWrite` object; replaces the number and the text. A new number
renumbers the group's sections to start with it, and their names follow;
identifiers do not change. `204 No Content` · `400 Bad Request` ·
`404 Not Found` · `409 Conflict` (another group has the number) ·
`401 Unauthorized`.

### Delete a group

`DELETE /api/v1/standards/{identifier}/groups/{groupIdentifier}` — only an
empty group can be deleted; delete its sections first. `204 No Content` ·
`400 Bad Request` · `404 Not Found` · `409 Conflict` (still has sections) ·
`401 Unauthorized`.

### Create a section

`POST /api/v1/standards/{identifier}/groups/{groupIdentifier}/sections` — body
`{ "text": "..." }`, **required**, at most 200 characters. The section is
placed last in the group and numbered after it (e.g. `1.4`); it starts
`selected` with status `IN_PROGRESS`, as in the user interface. Set the rest
with [update a section](#update-a-section). `201 Created` — the
`StandardSection` · `400 Bad Request` · `404 Not Found` · `409 Conflict` (could
not be created — try again) · `401 Unauthorized`.

### Reorder the sections of a group

`POST /api/v1/standards/{identifier}/groups/{groupIdentifier}/sections/reorder`
— body is an array of the identifiers of **all** sections of the group, in the
new order. They are numbered 1, 2, 3 … in that order, and their names follow.
`204 No Content` · `400 Bad Request` (the list is not every section of the
group exactly once) · `404 Not Found` · `401 Unauthorized`.

```json
[ "egen-standard_1.2", "egen-standard_1.1", "egen-standard_1.3" ]
```

### Delete a section

`DELETE /api/v1/standards/{identifier}/sections/{sectionIdentifier}` — deletes
the section and its relations, and renumbers the sections after it so there
are no gaps. `204 No Content` · `400 Bad Request` · `404 Not Found` ·
`401 Unauthorized`.

### The `StandardGroupWrite` object

| Field | Type | Notes |
|---|---|---|
| `number` | string | **Required.** Digits separated by dots, e.g. `1` or `5.2`, at most 9 digits in all. Unique in the standard; the numbers of the group's sections start with it |
| `text` | string | **Required.** At most 255 characters |

```json
{ "number": "1", "text": "Adgangsstyring" }
```
