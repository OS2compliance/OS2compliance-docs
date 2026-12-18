---
title: Threat catalogs
layout: default
parent: API
nav_order: 16
---

# Threat catalogs

Base path: `/api/v1/threat-catalogs`

A threat catalog (trusselskatalog) is a list of threats that
[risk assessments](risk-assessments) assess. A risk assessment assesses every
threat of the catalogs selected on it, so a threat added to a catalog shows
up, unanswered, in every risk assessment that uses the catalog.

Catalogs and threats are identified by a string `identifier`, not a numeric
ID. They have no `version`, so the last update wins.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/threat-catalogs` | List all threat catalogs |
| `GET` | `/api/v1/threat-catalogs/{identifier}` | Fetch a catalog with its threats |
| `POST` | `/api/v1/threat-catalogs` | Create a catalog |
| `PUT` | `/api/v1/threat-catalogs/{identifier}` | Update a catalog |
| `DELETE` | `/api/v1/threat-catalogs/{identifier}` | Delete a catalog |
| `GET` | `/api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}` | Fetch a threat |
| `POST` | `/api/v1/threat-catalogs/{identifier}/threats` | Create a threat |
| `PUT` | `/api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}` | Update a threat |
| `DELETE` | `/api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}` | Delete a threat |
| `POST` | `/api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}/move-up` | Move a threat up within its type |
| `POST` | `/api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}/move-down` | Move a threat down within its type |

### List

`GET /api/v1/threat-catalogs` — returns an array (not paged) of all
`ThreatCatalog` objects ordered by name, hidden catalogs included. `threats`
is left out; fetch a single catalog to get them. `200 OK` ·
`401 Unauthorized`.

### Fetch

`GET /api/v1/threat-catalogs/{identifier}` — the catalog with its `threats`,
ordered by `threatType` and then `sortKey`. `200 OK` · `404 Not Found` ·
`401 Unauthorized`.

### Create

`POST /api/v1/threat-catalogs` — body is a `ThreatCatalog` object. Returns the
created catalog. `201 Created` · `400 Bad Request` · `401 Unauthorized` ·
`409 Conflict` (the identifier is taken, also by a deleted catalog).

### Update

`PUT /api/v1/threat-catalogs/{identifier}` — replaces `name` and `hidden`;
`hidden` that is left out becomes `false`. `identifier` can be left out, and if
sent it must be unchanged. The threats are changed through their own
endpoints. `204 No Content` · `400 Bad Request` · `404 Not Found` ·
`401 Unauthorized`.

### Delete

`DELETE /api/v1/threat-catalogs/{identifier}` — deletes the catalog and its
threats. `204 No Content` · `404 Not Found` · `401 Unauthorized` ·
`409 Conflict` (a risk assessment uses the catalog).

---

## The `ThreatCatalog` object

| Field | Type | Notes |
|---|---|---|
| `identifier` | string | Optional on create; a unique one is generated when it is left out. Letters, digits, `.`, `-` and `_`, at most 255 characters. Cannot be changed |
| `name` | string | **Required** |
| `hidden` | boolean | Leaves the catalog out of the list the user interface offers when a risk assessment is created. It can still be selected through the API. Defaults to `false` |
| `inUse` | boolean | Read-only. Whether a risk assessment uses the catalog |
| `threats` | array of `ThreatCatalogThreat` | Read-only. Only included when fetching a single catalog |

### Example — fetch response

```json
{
  "identifier": "it-sikkerhed",
  "name": "IT-sikkerhed",
  "hidden": false,
  "inUse": true,
  "threats": [
    {
      "identifier": "it-sikkerhed-brand",
      "threatType": "Fysiske trusler",
      "description": "Brand i serverrummet",
      "sortKey": 1,
      "rights": false,
      "inUse": true
    }
  ]
}
```

---

## Threats

A threat belongs to one catalog. Threat identifiers are unique across all
catalogs, and a risk assessment refers to a catalog threat by its identifier
alone, as `catalogThreatIdentifier` (see
[Risk assessments](risk-assessments#threats)). Within a catalog, threats are
grouped by `threatType` and ordered by `sortKey` within each type.

### Fetch a threat

`GET /api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}` —
`200 OK` · `404 Not Found` (catalog not found, or the threat is not in it) ·
`401 Unauthorized`.

### Create a threat

`POST /api/v1/threat-catalogs/{identifier}/threats` — body is a
`ThreatCatalogThreat` object. The threat is placed last among the threats of
its type. Returns the created threat. `201 Created` · `400 Bad Request` ·
`404 Not Found` · `401 Unauthorized` · `409 Conflict` (a threat in any catalog
has the identifier).

### Update a threat

`PUT /api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}` —
replaces `threatType` and `description`. A threat that gets a new type is
placed last among the threats of that type. `identifier` can be left out, and
if sent it must be unchanged. `204 No Content` · `400 Bad Request` ·
`404 Not Found` · `401 Unauthorized`.

### Delete a threat

`DELETE /api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}` —
`204 No Content` · `404 Not Found` · `401 Unauthorized` · `409 Conflict` (the
threat has an answer in a risk assessment, see `inUse`).

### Move a threat

`POST /api/v1/threat-catalogs/{identifier}/threats/{threatIdentifier}/move-up`
and `.../move-down` — no body. Swaps the threat with the one above or below it
within the same `threatType`; nothing happens if it is already first or last.
`204 No Content` · `404 Not Found` · `401 Unauthorized`.

## The `ThreatCatalogThreat` object

| Field | Type | Notes |
|---|---|---|
| `identifier` | string | Optional on create; a unique one is generated when it is left out. Same format as a catalog identifier. Cannot be changed |
| `threatType` | string | **Required.** Free text that groups the threats of the catalog |
| `description` | string | **Required** |
| `sortKey` | integer | Read-only. Order within `threatType`; change it with move-up and move-down |
| `rights` | boolean | Read-only. Whether the threat concerns the rights of the registered persons. Only set on the catalogs that come with OS2compliance |
| `inUse` | boolean | Read-only. Whether the threat has an answer in a risk assessment. An answer is created the first time anything is written to the threat in a risk assessment; resetting it does not remove it, removing the catalog from the risk assessment does |
