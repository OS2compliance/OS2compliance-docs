---
title: Assets
layout: default
parent: API
nav_order: 2
---

# Assets

Base path: `/api/v1/assets`

An asset represents an IT system or other registered asset in OS2compliance,
including its owners, supplier(s), supervision/data-processing details and any
custom properties.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/assets` | List all assets (paged) |
| `GET` | `/api/v1/assets/{id}` | Fetch a single asset |
| `POST` | `/api/v1/assets` | Create a new asset |
| `PUT` | `/api/v1/assets/{id}` | Update an existing asset |
| `DELETE` | `/api/v1/assets/{id}` | Delete an asset |
| `GET` | `/api/v1/assets/{id}/oversights` | List the oversights of an asset |
| `POST` | `/api/v1/assets/{id}/oversights` | Register an oversight carried out on an asset |
| `GET` | `/api/v1/assets/{id}/tia` | Fetch whether the asset's TIA is accepted |
| `POST` | `/api/v1/assets/{id}/tia/accept` | Accept the asset's TIA |
| `POST` | `/api/v1/assets/{id}/tia/unaccept` | Remove the acceptance of the asset's TIA |

---

## List all assets

`GET /api/v1/assets`

Returns a [paged](api#pagination) list of non-deleted assets.

**Query parameters:** `page` (default `0`), `pageSize` (default `100`, max `500`).

**Responses:** `200 OK` — a page of `Asset` objects · `401 Unauthorized`.

## Fetch an asset

`GET /api/v1/assets/{id}`

**Responses:** `200 OK` — an `Asset` · `404 Not Found` · `401 Unauthorized`.

## Create an asset

`POST /api/v1/assets`

Body: an `AssetCreate` object. Returns the created `Asset` (including its
generated `id` and `version`).

Left out, `active` is `true`, `aiStatus` is `UNDECIDED`, and the asset has no
`operationResponsibleUsers` — they are not set to the system owners.

**Responses:** `201 Created` — the created `Asset` · `400 Bad Request` (e.g.
unknown user, supplier, department or asset type) · `401 Unauthorized`.

## Update an asset

`PUT /api/v1/assets/{id}`

Updates an asset. Follow the read-modify-write pattern: `GET` the asset first,
change the fields you need, and `PUT` the **complete** entity back. The
`version` you send must match the current version or the request fails with
`409 Conflict`.

> **NOTICE!** `properties` are used by multiple parties — never remove unknown
> properties, and prefix your own properties so they are unique. See
> [custom properties](api#custom-properties).

Body: an `AssetUpdate` object.

- `assetType` must be sent.
- A field left out is cleared, `supplier` included. Exceptions, which are kept
  when left out: `active`, `aiStatus`, `operationResponsibleUsers`,
  `departments` and `maintainedFields`. For the list fields among them, an
  empty list removes them all.
- A system owner or operation responsible user who has since been deactivated
  is kept as long as you send them back.
- Setting `active` to `false` tags the asset's open tasks *Inaktivt aktiv* and
  notifies the responsible users by mail.
- Fields in `lockedFields` must be sent back as read — see
  [fields maintained by another system](#fields-maintained-by-another-system).

**Responses:** `204 No Content` · `404 Not Found` · `401 Unauthorized` ·
`409 Conflict` (version mismatch) · `422 Unprocessable Entity` (changes or
maintains a locked field) · `400 Bad Request` (e.g. unknown asset type,
supervision model, user, supplier or department).

## Delete an asset

`DELETE /api/v1/assets/{id}`

**Responses:** `204 No Content` · `404 Not Found` · `401 Unauthorized`.

---

## Fields maintained by another system

A system can mark fields on an asset as maintained by it. They are locked in
OS2compliance, so users cannot change them, and are marked with the system's
icon and the text "Vedligeholdes i *name* – rettes dér".

- Send `maintainedFields` on create or update with the fields your key
  maintains. On update, a field not listed is released, an empty list releases
  them all, and leaving `maintainedFields` out keeps them.
- A field has only one owner. `lockedFields` lists the fields another system
  maintains, OS2kitos included. Send them back as read: an update that changes
  or maintains one of them is rejected with `422`, and the error body lists
  them in `lockedFields`.
- On an asset from OS2kitos, `name`, `criticality` and `archive` can be changed
  but not maintained, as OS2kitos may write them.
- Properties prefixed `kitos_` and the property `old_kitos_usage_uuid` belong to
  OS2kitos. They cannot be set on create, are kept when left out on update, and
  can only be sent back unchanged — otherwise `400 Bad Request`.
- Blocking or renewing the key keeps its fields locked; deleting it releases
  them (see [API keys](authentication#api-keys)).

Fields that can be maintained: `name`, `assetType`, `description`,
`systemOwners`, `responsibleUsers`, `operationResponsibleUsers`, `departments`,
`supplier`, `active`, `criticality`, `assetStatus`, `assetCategory`,
`sociallyCritical`, `aiStatus`, `emergencyPlanLink`, `reEstablishmentPlanLink`,
`contractLink`, `contractDate`, `contractTermination`, `terminationNotice`,
`archive`, `productLinks`.

### Example — 422 response

```json
{
  "timestamp": "2026-12-17T11:20:17+01:00",
  "status": 422,
  "error": "Maintained by another system: supplier (OS2kitos)",
  "path": "/api/v1/assets/1",
  "lockedFields": [ "supplier" ]
}
```

---

## The `Asset` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | Internal ID in OS2compliance. Read-only |
| `version` | integer | Optimistic-locking version. Must match on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only. A key's name when created through the API |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only. A key's name when last changed through the API |
| `name` | string | **Required.** Name of the asset |
| `active` | boolean | Whether the asset is active |
| `systemOwners` | array of [User](users#the-user-object) | System owners |
| `responsibleUsers` | array of [User](users#the-user-object) | Responsible users |
| `operationResponsibleUsers` | array of [User](users#the-user-object) | Operation responsible users (driftsansvarlige). Must be active when added |
| `departments` | array of [Organisation](organisations#the-organisation-object) | Responsible departments (ansvarlige forvaltninger) |
| `description` | string | Asset description |
| `aiStatus` | enum | Usage of AI: `YES`, `NO`, `UNDECIDED` |
| `assetType` | object `{ identifier, name }` | Type of the asset, a value of the `asset-type` [choice list](choice-lists) |
| `dataProcessingAgreementStatus` | enum | `YES`, `NO`, `ON_GOING`, `NOT_RELEVANT` |
| `dataProcessingAgreementDate` | date | |
| `dataProcessingAgreementLink` | string | |
| `supervisoryModel` | object `{ identifier }` | Supervision model, a value of the `supervision-model` [choice list](choice-lists) |
| `nextInspection` | enum | `DATE`, `MONTH`, `QUARTER`, `HALF_YEAR`, `YEAR`, `EVERY_2_YEARS`, `EVERY_3_YEARS`, `EVERY_4_YEARS`, `DBS` |
| `nextInspectionDate` | date | |
| `assetStatus` | enum | `READY`, `ON_GOING`, `NOT_STARTED` |
| `criticality` | enum | `CRITICAL`, `NON_CRITICAL` |
| `assetCategory` | string | `GREEN`, `YELLOW`, `WHITE`, `RED` for the original categories, also if renamed; any other category by its name in the *Kategori af aktiv* choice list. Empty clears it |
| `sociallyCritical` | boolean | |
| `emergencyPlanLink` | string | |
| `reEstablishmentPlanLink` | string | |
| `contractLink` | string | |
| `contractDate` | date | |
| `contractTermination` | date | |
| `terminationNotice` | string | e.g. `"3 uger"` |
| `archive` | enum | `UNDECIDED`, `B`, `K`, `BK`, `KD`, `KB`, `DK`, `DD`, `UNKNOWN`, `PRESERVEDATACANDISCARDDOCUMENTS` |
| `supplier` | [Supplier](suppliers) (shallow `{ id, name }`) | Main supplier |
| `subSuppliers` | array of supplier `{ id, name }` | Sub-suppliers |
| `properties` | array of `{ key, value }` | [Custom properties](api#custom-properties) |
| `productLinks` | array of string | |
| `maintainedFields` | array of string | The fields your key maintains. See [above](#fields-maintained-by-another-system) |
| `lockedFields` | array of string | Read-only. The fields another system maintains |

### Write payloads

When **creating** (`AssetCreate`) or **updating** (`AssetUpdate`) an asset, a
few fields differ from the read representation:

- `version` is **required** on update (and must match the current version);
  it is not sent on create.
- References to other resources are sent as lightweight objects, not full
  entities:
  - Users (`systemOwners`, `responsibleUsers`, `operationResponsibleUsers`) are
    sent as `{ "uuid": "..." }`.
  - Departments are sent as `{ "uuid": "..." }`.
  - Suppliers (`supplier`, `subSuppliers`) are sent as `{ "id": ... }`.
  - `assetType` and `supervisoryModel` are referenced by their `identifier`.
- `lockedFields` is not sent.

Only `name` is required on create; on update also `version` and `assetType`.

### Example — fetch response

```json
{
  "id": 1,
  "version": 1,
  "createdAt": "2023-09-27T11:20:17+02:00",
  "createdBy": "CMDB",
  "name": "OS2compliance",
  "active": true,
  "description": "A long description of the asset",
  "aiStatus": "NO",
  "assetType": { "identifier": "asset-type-it-system-83AF9E", "name": "IT-system" },
  "dataProcessingAgreementStatus": "ON_GOING",
  "assetStatus": "READY",
  "criticality": "CRITICAL",
  "assetCategory": "GREEN",
  "sociallyCritical": true,
  "archive": "UNDECIDED",
  "supplier": { "id": 1, "name": "Digital Identity ApS" },
  "responsibleUsers": [
    { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983", "userId": "kbp", "name": "Kaspar Bach Pedersen", "email": "eksempel@email.com" }
  ],
  "departments": [
    { "uuid": "a1b2c3d4-0000-0000-0000-000000000000", "name": "IT-afdelingen", "active": true }
  ],
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ],
  "productLinks": [ "https://www.os2.eu/os2compliance" ],
  "maintainedFields": [ "name", "supplier" ],
  "lockedFields": []
}
```

### Example — create request

```json
{
  "name": "OS2compliance",
  "description": "A long description of the asset",
  "assetType": { "identifier": "asset-type-it-system-83AF9E" },
  "dataProcessingAgreementStatus": "ON_GOING",
  "assetStatus": "READY",
  "supplier": { "id": 1 },
  "responsibleUsers": [ { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983" } ],
  "operationResponsibleUsers": [ { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983" } ],
  "departments": [ { "uuid": "a1b2c3d4-0000-0000-0000-000000000000" } ],
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ],
  "maintainedFields": [ "name", "supplier" ]
}
```

---

## Oversights

Base path: `/api/v1/assets/{id}/oversights`

The oversights (tilsyn) carried out on an asset.

### List

`GET /api/v1/assets/{id}/oversights` — all oversights of the asset, newest
first (not paged). `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Register

`POST /api/v1/assets/{id}/oversights` — works like carrying out an oversight in
the user interface:

- The oversight is saved on the asset.
- The asset's next oversight date is set to `newInspectionDate` when its
  `nextInspection` is `DATE`, to `creationDate` plus the interval for interval
  frequencies, and cleared for `DBS` or no frequency.
- The asset's oversight task, if any, is completed with a log carrying the
  status and conclusion, and gets the new date as its next deadline.

Use this instead of [completing](tasks#completing-a-task) the oversight task, which logs the task
without registering an oversight.

`201 Created` — the registered `Oversight` · `400 Bad Request` (unknown user or
supervision model, `newInspectionDate` missing or not allowed, link too long) ·
`404 Not Found` · `401 Unauthorized`.

### The `Oversight` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | Read-only |
| `responsibleUser` | [User](users#the-user-object) | **Required.** The user who carried out the oversight. On write, send `{ "uuid": "..." }` |
| `supervisionModel` | object `{ identifier, name }` | A value of the `supervision-model` [choice list](choice-lists). Defaults to the asset's supervision model |
| `conclusion` | string | Max 4096 characters |
| `status` | enum | **Required.** `RED`, `YELLOW`, `GREEN` |
| `dbsLink` | string | Link to the report in DBS. `https://` is added without a scheme; max 1024 characters including it |
| `internalDocumentationLink` | string | As `dbsLink` |
| `creationDate` | date | The date the oversight was carried out. Defaults to today |
| `newInspectionDate` | date | Required when the asset's `nextInspection` is `DATE`, rejected otherwise |

### Example — register request

```json
{
  "responsibleUser": { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983" },
  "status": "GREEN",
  "conclusion": "No remarks",
  "dbsLink": "https://example.com/report/123",
  "creationDate": "2026-12-01"
}
```

---

## TIA

Base path: `/api/v1/assets/{id}/tia`

Acceptance of the asset's transfer impact assessment (TIA). An accepted TIA is
locked for editing. All endpoints answer `404 Not Found` if the asset does not
exist or has no TIA.

### Fetch

`GET /api/v1/assets/{id}/tia` — `200 OK` · `404 Not Found` · `401 Unauthorized`.

| Field | Type | Notes |
|---|---|---|
| `accepted` | boolean | |
| `acceptedDate` | date | |
| `acceptedByUuid` | string | |
| `acceptedByName` | string | |
| `acceptedComment` | string | |

### Accept

`POST /api/v1/assets/{id}/tia/accept` — the date is today. Accepting an
accepted TIA changes nothing.

```json
{
  "acceptedBy": { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983" },
  "comment": "Approved"
}
```

`acceptedBy` is **required**. `204 No Content` · `400 Bad Request` (unknown
user) · `404 Not Found` · `401 Unauthorized`.

### Remove acceptance

`POST /api/v1/assets/{id}/tia/unaccept` — no body. The TIA can be edited again.
`204 No Content` · `404 Not Found` · `401 Unauthorized`.
