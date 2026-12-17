---
title: Risk assessments
layout: default
parent: API
nav_order: 8
---

# Risk assessments

Base path: `/api/v1/risk-assessments`

A risk assessment (risikovurdering) assesses a set of threats for an asset, a
register, a supplier or a scenario. Its threats are the threats of the
[threat catalogs](threat-catalogs) selected on it plus any custom threats added
to it. The risk assessment, the answers to its threats, its custom threats and
the precautions of each threat are separate resources.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/risk-assessments` | List all risk assessments (paged) |
| `GET` | `/api/v1/risk-assessments/{id}` | Fetch a single risk assessment |
| `POST` | `/api/v1/risk-assessments` | Create a new risk assessment |
| `PUT` | `/api/v1/risk-assessments/{id}` | Update an existing risk assessment |
| `DELETE` | `/api/v1/risk-assessments/{id}` | Delete a risk assessment |
| `PUT` | `/api/v1/risk-assessments/{id}/hidden` | Opt out of a risk assessment, or opt in again |
| `GET` | `/api/v1/risk-assessments/{id}/threats` | Fetch the threats and their answers |
| `PUT` | `/api/v1/risk-assessments/{id}/threats` | Replace the answers to all threats |
| `PUT` | `/api/v1/risk-assessments/{id}/threats/catalog/{threatIdentifier}` | Replace the answer to one catalog threat |
| `PUT` | `/api/v1/risk-assessments/{id}/threats/custom/{threatId}` | Replace the answer to one custom threat |
| `PUT` | `/api/v1/risk-assessments/{id}/threats/precautions` | Set the precautions of a threat |
| `POST` | `/api/v1/risk-assessments/{id}/custom-threats` | Create a custom threat |
| `PUT` | `/api/v1/risk-assessments/{id}/custom-threats/{threatId}` | Update a custom threat |
| `DELETE` | `/api/v1/risk-assessments/{id}/custom-threats/{threatId}` | Delete a custom threat |

### List

`GET /api/v1/risk-assessments` — query parameters `page` (default `0`),
`pageSize` (default `100`, max `500`). Returns a [page](api#pagination) of
`RiskAssessment` objects ordered by `id`, including opted-out ones (see
`hidden`). `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/risk-assessments/{id}` — `200 OK` · `404 Not Found` ·
`401 Unauthorized`.

### Create

`POST /api/v1/risk-assessments` — body is a `RiskAssessmentCreate` object.
Works like creating a risk assessment in the user interface, except that no
task is created and no mail is sent. Returns the created risk assessment with
its overall `assessment` calculated.

`201 Created` · `401 Unauthorized` · `400 Bad Request` when:

- `name` or `type` is missing;
- `assets`, `register` and `supplier` do not fit `type` (see the field table);
- none of `registered`, `organisation` and `society` is `true` on a risk
  assessment that is not external;
- `threatCatalogs` is sent together with `externalLink`;
- a referenced user, organisation unit, asset, register, supplier, tag or
  threat catalog does not exist.

### Update

`PUT /api/v1/risk-assessments/{id}` — read-modify-write; the `version` must
match the current version. Send the complete entity back: fields and lists
that are left out are cleared, and `assets`, `register` or `supplier` replace
what the risk assessment is about.

- `type` must be sent unchanged.
- `registered`, `organisation`, `society`, `authenticity` and `inherit` are
  ignored — they are set on create only.
- `externalLink` can only be sent for an external risk assessment.
- `hidden`, `nextRevision` and `revisionInterval` cannot be set here.

> **Removing a threat catalog deletes the answers to its threats.** This
> cannot be undone.

> **NOTICE!** `properties` are used by multiple parties — never remove unknown
> properties, and prefix your own properties so they are unique. See
> [custom properties](api#custom-properties).

`204 No Content` · `400 Bad Request` (a rule above is broken, or as for
create apart from the `registered`/`organisation`/`society` rule) ·
`404 Not Found` · `401 Unauthorized` · `409 Conflict` (version mismatch).

### Delete

`DELETE /api/v1/risk-assessments/{id}` — deletes the risk assessment together
with the controls (tasks of type `CHECK`) related to it and every task and
control related to its threats. `204 No Content` · `404 Not Found` ·
`401 Unauthorized`.

### Opt out

`PUT /api/v1/risk-assessments/{id}/hidden` — body `{ "hidden": true }` opts
out of the risk assessment, `{ "hidden": false }` opts in again. `hidden` is
**required**. Sending the current value again changes nothing. No `version` is
sent. `204 No Content` · `400 Bad Request` · `404 Not Found` ·
`401 Unauthorized`.

---

## The `RiskAssessment` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance. Read-only |
| `version` | integer | [Optimistic-locking](api#optimistic-locking-the-version-field) version. **Required** on update |
| `createdAt` | date-time | Read-only |
| `createdBy` | string | Read-only |
| `updatedAt` | date-time | Read-only |
| `updatedBy` | string | Read-only |
| `name` | string | **Required** |
| `type` | enum | **Required.** `ASSET`, `REGISTER`, `SCENARIO`, `SUPPLIER`. Cannot be changed |
| `fromExternalSource` | boolean | Read-only. `true` for an external risk assessment, which only links to an analysis made elsewhere and has no threat catalogs and no threats |
| `externalLink` | string | Link to the external analysis. Sending it on create makes the risk assessment external, which cannot be changed afterwards |
| `responsibleUser` | [User](users#the-user-object) | On write, send `{ "uuid": "..." }` |
| `responsibleOu` | [Organisation](organisations#the-organisation-object) | Responsible organisation unit. On write, send `{ "uuid": "..." }` |
| `presentAtMeeting` | array of [User](users#the-user-object) | Users present at the meeting. On write, send `{ "uuid": "..." }` per user |
| `threatCatalogs` | array of `{ identifier, name }` | The selected [threat catalogs](threat-catalogs). On write, send `{ "identifier": "..." }` |
| `assets` | array of `{ id, name }` | [Assets](assets). **Required** for type `ASSET`, not allowed for other types. On write, send `{ "id": ... }` |
| `register` | `{ id, name }` | [Register](registers). **Required** for type `REGISTER`, not allowed for other types. On write, send `{ "id": ... }` |
| `supplier` | `{ id, name }` | [Supplier](suppliers). **Required** for type `SUPPLIER`, not allowed for other types. On write, send `{ "id": ... }` |
| `registered` | boolean | Assess the consequences for the registered persons. Set on create only |
| `organisation` | boolean | Assess the consequences for the organisation. Set on create only |
| `society` | boolean | Assess the consequences for society. Set on create only |
| `authenticity` | boolean | Also assess authenticity for society; only takes effect together with `society`. Set on create only |
| `inherit` | boolean | Type `ASSET` only: the highest consequences from the consequence assessments of the registers related to the assets are copied into the answers to all catalog threats. Set on create only |
| `comment` | string | |
| `assessment` | enum | Read-only. `RED`, `ORANGE`, `GREEN`, `LIGHT_GREEN`, `YELLOW`. Calculated from the highest risk among the threats; omitted while no threat has both a probability and a consequence |
| `nextRevision` | date | Read-only. Set through the risk assessment's revision control |
| `revisionInterval` | enum | Read-only. `NONE`, `MONTHLY`, `EVERY_2_MONTHS`, `EVERY_3_MONTHS`, `QUARTERLY`, `EVERY_4_MONTHS`, `HALF_YEARLY`, `YEARLY`, `EVERY_SECOND_YEAR`, `EVERY_THIRD_YEAR`, `EVERY_FOURTH_YEAR`. Set through the revision control |
| `hidden` | boolean | Read-only. Whether the risk assessment is opted out — see [Opt out](#opt-out) |
| `tags` | array of `{ id, value }` | [Tags](tags). On write, send `{ "id": ... }` |
| `properties` | array of `{ key, value }` | [Custom properties](api#custom-properties) |

`SCENARIO` risk assessments have no assets, register or supplier. On create,
at least one of `registered`, `organisation` and `society` must be `true`
unless `externalLink` is sent; an external risk assessment ignores these and
`inherit`, and must not have `threatCatalogs`.

### Example — create request

```json
{
  "name": "Risikovurdering af sagsbehandlingssystem",
  "type": "ASSET",
  "responsibleUser": { "uuid": "f2dad6d3-79a3-426b-986f-ac568d759983" },
  "responsibleOu": { "uuid": "d223b3d3-dabe-4d68-9fa8-2b0f27cf1626" },
  "threatCatalogs": [ { "identifier": "it-sikkerhed" } ],
  "assets": [ { "id": 1 } ],
  "registered": true,
  "organisation": true,
  "tags": [ { "id": 3 } ],
  "properties": [ { "key": "mysystem_id", "value": "1234ABC" } ]
}
```

---

## Threats

The threats of a risk assessment are the threats of its selected catalogs,
followed by its [custom threats](#custom-threats). Each threat carries the
answer given to it; the answer is created the first time anything is written
to the threat. External risk assessments have no threats, so every threat
endpoint gives `404 Not Found` for them. The threat endpoints take no
`version`.

Probability, consequences and residual risk are integers on the risk scale
configured in the installation, normally `1`–`4`. A value outside the scale
gives `400 Bad Request` with the valid values in the message.

### Fetch threats

`GET /api/v1/risk-assessments/{id}/threats` — returns `{ "threats": [ ... ] }`,
a list (not paged) of `RiskThreat` objects: the threats of the selected
catalogs, catalog by catalog and ordered by `threatType` and `sortKey`, then
the custom threats. `200 OK` ·
`404 Not Found` · `401 Unauthorized`.

### Replace all answers

`PUT /api/v1/risk-assessments/{id}/threats` — body `{ "threats": [ ... ] }`.
Each entry names its threat by exactly one of `catalogThreatIdentifier` and
`customThreatId`, and replaces the answer to that threat: values that are left
out are removed. The overall `assessment` is calculated again.

> **Threats that are left out are reset to unanswered** — their values are
> removed and they are no longer marked as not relevant. An empty or missing
> list resets every threat. Use the single-threat endpoints below to change one threat.
> Precautions and tasks linked to a threat are kept.

`204 No Content` · `404 Not Found` · `401 Unauthorized` ·
`400 Bad Request` when:

- an entry names both or neither of `catalogThreatIdentifier` and
  `customThreatId`, or the same threat is sent twice;
- a catalog threat is not in a selected catalog, or a custom threat does not
  belong to the risk assessment;
- a value is outside the scale;
- a consequence is sent for an area the risk assessment does not assess, e.g.
  `confidentialitySociety` when `society` is `false`.

### Replace the answer to one threat

`PUT /api/v1/risk-assessments/{id}/threats/catalog/{threatIdentifier}` for a
catalog threat, `PUT /api/v1/risk-assessments/{id}/threats/custom/{threatId}`
for a custom threat. Body is one `RiskThreat`; the threat is given by the
path, so its identifier can be left out of the body, and if sent it must
match. Replaces the answer to that threat only — values that are left out are
removed — and calculates the overall `assessment` again.

`204 No Content` · `400 Bad Request` (invalid values, or the body names
another threat) · `404 Not Found` (also when the threat is not in a selected
catalog, or is not a custom threat of the risk assessment) ·
`401 Unauthorized`.

### Set the precautions of a threat

`PUT /api/v1/risk-assessments/{id}/threats/precautions` — replaces the
[precautions](precautions) of one threat, like the user interface: precautions
that are left out are removed from the threat. The precautions are also
related to the assets of the risk assessment, and an asset never loses a
precaution through this endpoint. The precautions of each threat are read
from `precautionIds` on the threats.

| Field | Type | Notes |
|---|---|---|
| `catalogThreatIdentifier` | string | A threat of a selected catalog. Send this or `customThreatId` |
| `customThreatId` | integer | A custom threat of the risk assessment. Send this or `catalogThreatIdentifier` |
| `precautionIds` | array of integer | **Required.** IDs of the precautions the threat has afterwards. `[]` removes them all |

`204 No Content` · `400 Bad Request` (the threat is named by both or neither
field, or the threat or a precaution does not exist) · `404 Not Found` ·
`401 Unauthorized`.

Tasks linked to a threat are created in the user interface; the threat
endpoints neither show nor change them.

## The `RiskThreat` object

| Field | Type | Notes |
|---|---|---|
| `catalogThreatIdentifier` | string | Identifier of a threat of a selected catalog. Send this or `customThreatId` |
| `customThreatId` | integer | `id` of a [custom threat](#the-customthreat-object). Send this or `catalogThreatIdentifier` |
| `catalogIdentifier` | string | Read-only. The catalog of a catalog threat |
| `threatType` | string | Read-only |
| `description` | string | Read-only |
| `sortKey` | integer | Read-only. Order within its `threatType` in the catalog, for catalog threats |
| `notRelevant` | boolean | Marks the threat as not relevant; its probability and consequences are then removed and ignored |
| `probability` | integer | |
| `confidentialityRegistered`, `integrityRegistered`, `availabilityRegistered` | integer | Consequences for the registered persons. Only if the risk assessment assesses `registered` |
| `confidentialityOrganisation`, `integrityOrganisation`, `availabilityOrganisation` | integer | Consequences for the organisation. Only if it assesses `organisation` |
| `confidentialitySociety`, `integritySociety`, `availabilitySociety` | integer | Consequences for society. Only if it assesses `society` |
| `authenticitySociety` | integer | Only if it assesses both `society` and `authenticity` |
| `problem` | string | Description of the problem |
| `additionalMeasures` | string | |
| `method` | enum | `NONE`, `ACCEPT`, `AVOID`, `SHARE`, `MITIGER`. How the threat is handled; defaults to `NONE` |
| `elaboration` | string | Elaboration on how the threat is handled |
| `residualRiskProbability` | integer | Probability after the measures. Removed when `method` is `NONE` or `ACCEPT` |
| `residualRiskConsequence` | integer | Consequence after the measures. Removed when `method` is `NONE` or `ACCEPT` |
| `precautionIds` | array of integer | Read-only. The [precautions](precautions) of the threat, see [Set the precautions of a threat](#set-the-precautions-of-a-threat) |

### Example — replace all answers

```json
{
  "threats": [
    {
      "catalogThreatIdentifier": "it-sikkerhed-brand",
      "probability": 2,
      "confidentialityRegistered": 1,
      "integrityRegistered": 2,
      "availabilityRegistered": 3,
      "problem": "Serverrummet har ikke automatisk brandslukning",
      "method": "MITIGER",
      "elaboration": "Der installeres brandslukningsanlæg",
      "residualRiskProbability": 1,
      "residualRiskConsequence": 2
    },
    { "customThreatId": 1234, "notRelevant": true }
  ]
}
```

---

## Custom threats

A custom threat is added to one risk assessment, in addition to the threats of
its catalogs. It is answered like any other threat, through [Threats](#threats),
with its `id` as `customThreatId`, and it is listed there too — there is no
endpoint that reads custom threats on their own. External risk assessments
have no custom threats (`404 Not Found`).

### Create a custom threat

`POST /api/v1/risk-assessments/{id}/custom-threats` — body is a `CustomThreat`
object. Returns the created custom threat with its `id`. `201 Created` ·
`400 Bad Request` · `404 Not Found` · `401 Unauthorized`.

### Update a custom threat

`PUT /api/v1/risk-assessments/{id}/custom-threats/{threatId}` — replaces
`threatType` and `description`. `204 No Content` · `400 Bad Request` ·
`404 Not Found` · `401 Unauthorized`.

### Delete a custom threat

`DELETE /api/v1/risk-assessments/{id}/custom-threats/{threatId}` — deletes the
threat and its answer; precautions and tasks linked to the answer are
unlinked. The overall `assessment` is calculated again. `204 No Content` ·
`404 Not Found` · `401 Unauthorized`.

## The `CustomThreat` object

| Field | Type | Notes |
|---|---|---|
| `id` | integer | ID in OS2compliance, used as `customThreatId`. Read-only |
| `threatType` | string | Free text |
| `description` | string | **Required** |
