---
title: Registers
layout: default
parent: API
nav_order: 7
---

# Registers

Base path: `/api/v1/registers`

A register is a record of processing activity (*behandlingsaktivitet*, listed
under *Fortegnelse* in the user interface). Its [data processing](#data-processing)
and [consequence assessment](#consequence-assessment) are separate
sub-resources under `/api/v1/registers/{id}`.

Fields that refer to a choice list take the `identifier` of a value in that
list — see [Choice lists](choice-lists).

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/registers` | List all registers (paged) |
| `GET` | `/api/v1/registers/{id}` | Fetch a single register |
| `POST` | `/api/v1/registers` | Create a new register |
| `PUT` | `/api/v1/registers/{id}` | Update an existing register |
| `DELETE` | `/api/v1/registers/{id}` | Delete a register |

### List

`GET /api/v1/registers` — query parameters `page` (default `0`), `pageSize`
(default `100`, max `500`). Returns a [page](api#pagination) of `Register`
objects ordered by `id`. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/registers/{id}` — `200 OK` · `404 Not Found` · `401 Unauthorized`.

### Create

`POST /api/v1/registers` — body is a `RegisterCreate` object. Returns the
created register. Without a `status` the register starts as *not started*. An
empty data processing and consequence assessment are created along with it.

`201 Created` · `400 Bad Request` (missing `name`, unknown user, organisation
unit, tag or KLE number, invalid choice-value identifier, property without key
or value) · `401 Unauthorized`.

### Update

`PUT /api/v1/registers/{id}` — read-modify-write; the `version` must match the
current version. Send the complete entity back: fields and lists that are left
out are cleared, except `status`, which is kept.

> **NOTICE!** `properties` are used by multiple parties — never remove unknown
> properties, and prefix your own properties so they are unique. See
> [custom properties](api#custom-properties).

`204 No Content` · `400 Bad Request` (as for create) · `404 Not Found` ·
`401 Unauthorized` · `409 Conflict` (version mismatch).

### Delete

`DELETE /api/v1/registers/{id}` — also deletes the register's data processing,
consequence assessment, relations and related controls ([tasks](tasks) of type
`CHECK`). `204 No Content` ·
`404 Not Found` · `401 Unauthorized`.

---

## The `Register` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance. Read-only |
| `version` | integer | [Optimistic-locking](api#optimistic-locking-the-version-field) version. **Required** on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `name` | string | **Required.** Name of the register |
| `description` | string | |
| `packageName` | string | Read-only. The prebundled package the register was created from, if any |
| `status` | object `{ identifier, name }` | Choice list `register-status`. On write, send `{ "identifier": "..." }` |
| `criticality` | enum | `CRITICAL`, `NON_CRITICAL` |
| `responsibleUsers` | array of [User](users#the-user-object) | On write, send `{ "uuid": "..." }` |
| `customResponsibleUsers` | array of [User](users#the-user-object) | Users who may edit the register without being responsible. On write, send `{ "uuid": "..." }` |
| `responsibleOus` | array of [Organisation](organisations#the-organisation-object) | Responsible organisation units. On write, send `{ "uuid": "..." }` |
| `departments` | array of [Organisation](organisations#the-organisation-object) | On write, send `{ "uuid": "..." }` |
| `registerRegarding` | array of `{ identifier, name }` | What the register regards. Choice list `record-of-processing-activity-regarding` |
| `informationResponsible` | string | Who is responsible for providing information |
| `emergencyPlanLink` | string | |
| `securityPrecautions` | string | |
| `purpose` | string | Purpose of the processing |
| `purposeNotes` | string | |
| `gdprChoices` | array of string | GDPR legal bases. Choice lists `register-gdpr`, `register-gdpr-p6` and `register-gdpr-p7` |
| `consent` | string | Description of the consent |
| `informationObligation` | enum | `YES`, `NO`, `UNKNOWN` |
| `informationObligationDesc` | string | |
| `supplementalLegalBasis` | string | |
| `otherLegalReferences` | string | |
| `relevantLegalReferences` | array of string | Accession numbers of KLE legal references |
| `kleMainGroups` | array of string | KLE main group numbers, e.g. `02` |
| `kleGroups` | array of string | KLE group numbers, e.g. `02.05` |
| `kleSubjects` | array of string | KLE subject numbers, e.g. `02.05.00` |
| `tags` | array of `{ id, value }` | [Tags](tags). On write, send `{ "id": ... }` |
| `properties` | array of `{ key, value }` | [Custom properties](api#custom-properties) |

Only `name` is required on create. The property `asset_assessment` is
maintained by OS2compliance: it is always kept, and is ignored if sent.

### Example — fetch response

```json
{
  "id": 1,
  "version": 1,
  "createdAt": "2023-09-27T11:20:17+02:00",
  "createdBy": "Bruger Brugersen",
  "name": "Sagsbehandling af byggesager",
  "description": "En beskrivelse af behandlingsaktiviteten",
  "status": { "identifier": "register-status-in-progress-123456", "name": "I gang" },
  "criticality": "CRITICAL",
  "responsibleUsers": [
    { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983", "userId": "kbp", "name": "Kaspar Bach Pedersen", "email": "eksempel@email.com" }
  ],
  "purpose": "Behandling af byggesager efter byggeloven",
  "gdprChoices": [ "register-gdpr-valp6", "register-gdpr-p6-e" ],
  "informationObligation": "YES",
  "kleMainGroups": [ "02" ],
  "kleGroups": [ "02.05" ],
  "tags": [ { "id": 3, "value": "GDPR" } ],
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ]
}
```

---

## Data processing

Base path: `/api/v1/registers/{id}/data-processing`

How the register processes personal data: who has access, how long it is
stored, and which categories of persons and information are processed and
passed on. It is created together with the register, so it can only be fetched
and replaced.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/registers/{id}/data-processing` | Fetch the data processing of a register |
| `PUT` | `/api/v1/registers/{id}/data-processing` | Replace the data processing of a register |

### Fetch

`GET /api/v1/registers/{id}/data-processing` — `200 OK` · `404 Not Found`
(register not found) · `401 Unauthorized`.

### Update

`PUT /api/v1/registers/{id}/data-processing` — replaces the data processing:
fields and lists that are left out are cleared. There is no `version`, so the
last update wins. `204 No Content` · `400 Bad Request` (invalid choice-value
identifier, missing `categoryIdentifier` or receiver `identifier`) ·
`404 Not Found` · `401 Unauthorized`.

### The `DataProcessing` object

| Field | Type | Notes |
|---|---|---|
| `accessWhoIdentifiers` | array of string | Who has access. Choice list `dp-access-who-list` |
| `accessCountIdentifier` | string | How many have access. Choice list `dp-access-count-list` |
| `personCountIdentifier` | string | How many persons are processed. Choice list `dp-count-processing-list` |
| `typesOfPersonalInformationFreetext` | string | Free text on the types of personal information |
| `storageTimeIdentifiers` | array of string | How long the information is stored. Choice list `dp-person-storage-duration-list` |
| `deletionProcedure` | enum | `YES`, `NO`, `UNKNOWN` |
| `deletionProcedureLink` | string | |
| `deletionAppliesToAll` | boolean | Whether the deletion procedure applies to all information. `false` when left out |
| `elaboration` | string | Elaboration on the storage |
| `userManagementProcedure` | enum | `YES`, `NO`, `UNKNOWN` |
| `userManagementProcedureLink` | string | |
| `loggingProcedure` | enum | `YES`, `NO`, `UNKNOWN` |
| `loggingProcedureLink` | string | |
| `remarks` | string | |
| `personCategories` | array of `DataProcessingCategory` | Categories of registered persons, see below |

A `DataProcessingCategory`:

| Field | Type | Notes |
|---|---|---|
| `categoryIdentifier` | string | **Required.** Category of registered persons. Choice list `dp-categories-list` |
| `informationIdentifiers` | array of string | Categories of information. Choice lists `dp-person-categories-list` and `dp-person-categories-sensitive-list` |
| `informationPassedOn` | enum | `YES`, `NO`, `UNKNOWN` |
| `receivers` | array of `{ identifier, location }` | `identifier` is **required**, choice list `dp-receiver-list`. `location` is `INSIDE_EU` or `OUTSIDE_EU` |
| `receiverComment` | string | |
| `note` | string | |

### Example — update request

```json
{
  "accessWhoIdentifiers": [ "dp-access-who-empl" ],
  "accessCountIdentifier": "dp-access-count-10-100",
  "personCountIdentifier": "dp-person-cnt-100-1000",
  "storageTimeIdentifiers": [ "dp-storage-duration-12mth" ],
  "deletionProcedure": "YES",
  "deletionProcedureLink": "https://example.com/sletteprocedure",
  "deletionAppliesToAll": true,
  "userManagementProcedure": "UNKNOWN",
  "loggingProcedure": "NO",
  "personCategories": [
    {
      "categoryIdentifier": "dp-categories-registered-adult",
      "informationIdentifiers": [ "dp-person-categories-regular" ],
      "informationPassedOn": "YES",
      "receivers": [ { "identifier": "dp-receiver-citizens", "location": "INSIDE_EU" } ]
    }
  ]
}
```

---

## Consequence assessment

Base path: `/api/v1/registers/{id}/consequence-assessment`

The consequences for the registered persons, the organisation and society if
the register's data is compromised. It is created together with the register,
so it can only be fetched and replaced.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/registers/{id}/consequence-assessment` | Fetch the consequence assessment of a register |
| `PUT` | `/api/v1/registers/{id}/consequence-assessment` | Replace the consequence assessment of a register |

### Fetch

`GET /api/v1/registers/{id}/consequence-assessment` — `200 OK` ·
`404 Not Found` (register not found) · `401 Unauthorized`.

### Update

`PUT /api/v1/registers/{id}/consequence-assessment` — replaces the consequence
assessment: values and columns that are left out are cleared. There is no
`version`, so the last update wins.

Every value must be on the installation's consequence scale (normally `1`–`4`).
`assessment` is calculated from the highest value. When `organisationColumns`
are sent, the three organisation values are calculated as the highest value of
each type across the columns, and any organisation values sent are ignored.

`204 No Content` · `400 Bad Request` (value not on the scale — the error lists
the valid values; unknown column identifier; the same column sent twice) ·
`404 Not Found` · `401 Unauthorized`.

### The `ConsequenceAssessment` object

| Field | Type | Notes |
|---|---|---|
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `assessment` | enum | Read-only. `RED`, `ORANGE`, `GREEN`, `LIGHT_GREEN`, `YELLOW`. Omitted when no values are set |
| `confidentialityRegistered` | integer | Consequence for the registered persons |
| `integrityRegistered` | integer | |
| `availabilityRegistered` | integer | |
| `registeredReason` | string | |
| `confidentialityOrganisation` | integer | Consequence for the organisation. Calculated when there are columns |
| `integrityOrganisation` | integer | Calculated when there are columns |
| `availabilityOrganisation` | integer | Calculated when there are columns |
| `organisationReason` | string | |
| `organisationColumns` | array of `ConsequenceAssessmentColumn` | Consequences per part of the organisation, see below |
| `confidentialitySociety` | integer | Consequence for society |
| `integritySociety` | integer | |
| `availabilitySociety` | integer | |
| `authenticitySociety` | integer | |
| `societyReason` | string | |

A `ConsequenceAssessmentColumn`:

| Field | Type | Notes |
|---|---|---|
| `identifier` | string | **Required.** Choice list `organisation-assessment-columns`. Each column only once |
| `name` | string | Read-only. Displayed name of the column |
| `confidentiality` | integer | |
| `integrity` | integer | |
| `availability` | integer | |

### Example — fetch response

```json
{
  "createdAt": "2023-09-27T11:20:17+02:00",
  "createdBy": "Bruger Brugersen",
  "assessment": "ORANGE",
  "confidentialityRegistered": 3,
  "integrityRegistered": 2,
  "availabilityRegistered": 1,
  "registeredReason": "Oplysningerne kan misbruges",
  "confidentialityOrganisation": 2,
  "integrityOrganisation": 2,
  "availabilityOrganisation": 2,
  "confidentialitySociety": 1,
  "integritySociety": 1,
  "availabilitySociety": 1,
  "authenticitySociety": 1
}
```
