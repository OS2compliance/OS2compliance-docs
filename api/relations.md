---
title: Relations
layout: default
parent: API
nav_order: 14
---

# Relations

Base path: `/api/v1/relations`

Relations (relationer) link two resources, for example an asset to a register,
a task to a document or a contact person to a supplier. A relation has no
direction: it is listed on both resources.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/relations?relatableId={id}` | List the relations of a resource |
| `POST` | `/api/v1/relations` | Relate two resources |
| `PUT` | `/api/v1/relations/{relationId}` | Replace the properties of a relation |
| `DELETE` | `/api/v1/relations/{relationId}` | Delete a relation |

### List

`GET /api/v1/relations` — query parameters `relatableId` (**required**, the ID
of the resource) and `type` (optional, only return relations to this kind of
resource, see below). Lists what the resource is related to, whichever side of
the relation it is on; relations to deleted resources are left out. Returns an
array of `Relation` objects (not paged). `200 OK` · `404 Not Found` (resource
not found or deleted) · `401 Unauthorized`.

### Create

`POST /api/v1/relations` — body is a `RelationCreate` object. If the two
resources are already related, nothing new is created and the existing relation
is returned with `200 OK`, so the call can safely be repeated; `properties`, if
sent, then replace the relation's properties. The returned `Relation` describes
`relatedId` as seen from `relatableId`. `201 Created` · `200 OK` (already
related) · `400 Bad Request` · `404 Not Found` (either resource not found or
deleted) · `401 Unauthorized`.

### Update

`PUT /api/v1/relations/{relationId}` — body is `{ "properties": { ... } }`.
Replaces the relation's properties; properties left out are removed. Relations
have no `version`, so the last update wins. `204 No Content` ·
`400 Bad Request` · `404 Not Found` · `401 Unauthorized`.

### Delete

`DELETE /api/v1/relations/{relationId}` — removes the relation and nothing
else. `204 No Content` · `400 Bad Request` · `404 Not Found` ·
`401 Unauthorized`.

---

## Which resources can be related

Every resource that can be related has an `id` that is unique across all kinds
of resources, so a relation refers to both sides by `id` alone — the ID of a
task, an asset or a document can be used directly, without a type. The kind of
the other side is returned as `relatedType`, and the same values are used by the
`type` filter:

| `relatedType` | Resource |
|---|---|
| `ASSET` | [Assets](assets) |
| `SUPPLIER` | [Suppliers](suppliers) |
| `CONTACT` | [Contacts](contacts) |
| `DOCUMENT` | [Documents](documents) |
| `TASK` | [Tasks](tasks), both tasks and controls |
| `REGISTER` | [Registers](registers) |
| `THREAT_ASSESSMENT` | [Risk assessments](risk-assessments) |
| `DPIA` | [DPIAs](dpias) |
| `INCIDENT` | [Incidents](incidents) |
| `PRECAUTION` | [Precautions](precautions) |
| `STANDARD_SECTION` | Sections of [standards](standards) |
| `TASK_LOG` | [Completions of a task](tasks#the-tasklog-object) |
| `THREAT_ASSESSMENT_RESPONSE` | Threats answered in a risk assessment |
| `DBSASSET`, `DBSOVERSIGHT` | Resources from the DBS integration |

Some relations are kept up by OS2compliance itself. Creating, updating or
deleting them gives `400 Bad Request`:

- Relations to `TASK_LOG`, `THREAT_ASSESSMENT_RESPONSE`, `DBSASSET` and
  `DBSOVERSIGHT`. The precautions of a risk assessment's threats are set
  through the [risk assessment](risk-assessments).
- What a risk assessment is about: a relation between a `THREAT_ASSESSMENT` and
  an `ASSET`, `REGISTER` or `SUPPLIER`. Change it through the
  [risk assessment](risk-assessments).
- Delete only: a relation between a generated task — one carrying the property
  `linked_doc`, `linked_threat`, `linked_dpia` or `linked_asset` — and a
  `DOCUMENT`, `THREAT_ASSESSMENT`, `DPIA` or `ASSET`. The task keeps the
  revision of what it was generated for up to date.

A resource cannot be related to itself (`400 Bad Request`).

The relations of an incident follow its answers: creating or updating an
[incident](incidents#answering-questions) sets its relations to exactly the
assets and suppliers it answers, removing any other relation of the incident.

## Relation properties

A relation can carry its own properties, as a JSON object of string keys and
values — unlike the `properties` array on resources. OS2compliance uses
`riskScale` on the relation between a register and an asset: the asset's weight
in the register's asset assessment, an integer percentage from `0` to `100`
(`100` if not set). The asset assessment is recalculated when such a relation
is created or its properties are updated.

## The `Relation` object

| Field | Type | Notes |
|---|---|---|
| `relationId` | integer | ID of the relation, used to update and delete it |
| `relatedId` | integer | ID of the resource on the other side |
| `relatedType` | enum | Kind of the resource on the other side, see above |
| `relatedName` | string | Name of the resource on the other side |
| `properties` | object | The relation's own properties, `{ "key": "value" }` |

## The `RelationCreate` object

| Field | Type | Notes |
|---|---|---|
| `relatableId` | integer | **Required.** ID of one of the two resources; it does not matter which |
| `relatedId` | integer | **Required.** ID of the other resource |
| `properties` | object | The relation's own properties |

### Example — create request

```json
{
  "relatableId": 120,
  "relatedId": 45,
  "properties": { "riskScale": "50" }
}
```
