---
title: DBS Platform
layout: default
parent: Integrations
has_children: false
---
# DBS Platform — Driftsguide
Denne guide beskriver udrulning af den nye DBS-integration (v2) pr. kommune.

## Konfigurationsoversigt

| Property | Påkrævet | Beskrivelse |
|---|---|---|
| `dbs.platform.client.base-path` | Ja | Base URL for DBS Platform API |
| `dbs.platform.client.api-key` | Ja | API-nøgle modtaget fra kommunen |
| `os2compliance.integrations.dbs.backfillFrom` | Ja (første gang) | Dato hvorfra historiske tilsyn hentes (YYYY-MM-DD). Default: `2026-01-01` |
| `os2compliance.integrations.dbs.enabled` | Ja | Skal være `true`. Default er `false`, og så kører DBS-sync ikke |
| `os2compliance.integrations.dbs.platform.cron` | Nej | Cron-udtryk for sync-skema. Default: `0 0 3 * * *` (kl. 03:00), men kan være sat pr. kommune |

## Udrulningsprocedure pr. kommune

### 1. Modtag API-nøgle

Kommunen opretter en API-nøgle i DBS-platformen og sender den sikkert via `kundenet.digital-identity.dk`. Kommunen oplyser desuden hvilken dato den gamle integration blev lukket ned — dette bruges som backfill-startdato.

### 2. Konfigurér miljøvariabler

Tilføj til kommunens konfiguration:

```properties
dbs.platform.client.base-path=https://api.dbsplatformen.dk
dbs.platform.client.api-key=<nøgle fra kommunen>
os2compliance.integrations.dbs.backfillFrom=<dato for nedlukning af gammel integration>
os2compliance.integrations.dbs.enabled=true
```

Det er `enabled=true`, der starter syncen — `base-path` og `api-key` aktiverer ikke noget i sig selv. Den gamle DBS-integration findes ikke længere i koden og skal ikke slås fra.

### 3. Deploy og verificér backfill

Deploy applikationen. Ved næste cron-kørsel (se `platform.cron` ovenfor) sker følgende automatisk:

1. Sync-tasken opdager at der ikke findes et tidligere sync-timestamp
2. `backfillFrom`-datoen bruges som `publishedAfter`-filter mod API'et
3. Historiske tilsyn hentes, og suppliers, systemer og oversights synkroniseres
4. Systemer kobles automatisk til eksisterende aktiver via `kitos_uuid`
5. Ved succes gemmes et timestamp — efterfølgende kørsler henter kun nyere tilsyn

### 4. Verificér i loggen

Søg efter følgende log-linjer for at bekræfte:

```
INFO  - Started: DBS Platform Sync
INFO  - Backfill run (no previous sync)
INFO  - Fetching audits from DBS Platform API with publishedAfter=<dato> (our clock: <tidspunkt>)
INFO  - Fetched <antal> audits from DBS Platform API
INFO  - Kitos cutover: <N> matched via kitos_uuid, <N> without match
INFO  - DBS Platform sync result: <N> new suppliers, <N> new systems, <N> new oversights, <N> updated oversights (of which <N> republished)
INFO  - Advancing dbs_platform_last_sync to <tidspunkt>
INFO  - Finished: DBS Platform Sync in <N> ms
```

Ting at tjekke:

- Antal hentede audits ser fornuftigt ud for kommunen
- "matched via kitos_uuid" viser at eksisterende aktiv-relationer er bevaret
- Ingen ERROR-linjer

### 5. Fjern backfillFrom (valgfrit)

Når backfill er kørt succesfuldt, kan `backfillFrom` fjernes fra konfigurationen. Den bruges kun når der ikke er et eksisterende sync-timestamp, så den har ingen effekt efter første kørsel.

## Fornyelse af API-nøgle

API-nøgler fra DBS-platformen udløber. Kommunen opretter en ny og sender den via `kundenet.digital-identity.dk`.

1. Udskift `dbs.platform.client.api-key` i kommunens konfiguration
2. Deploy — nøglen læses kun ved opstart
3. Bekræft efter næste cron-kørsel, at loggen viser `Finished: DBS Platform Sync` — den skrives ikke, hvis kaldet til DBS fejler
4. Bed kommunen deaktivere den gamle nøgle i DBS-platformen, hvis den ikke allerede er udløbet

`backfillFrom` skal ikke sættes igen. Sync-timestampet rykker ikke, mens nøglen er udløbet, så tilsyn udgivet i mellemtiden hentes ved første kørsel med den nye nøgle.

## Håndtering af fejlscenarier

### Ugyldig, udløbet eller manglende API-nøgle

Loggen viser en af:

```
ERROR - DBS Platform API error: HTTP 401 UNAUTHORIZED - …
ERROR - DBS Platform API error: HTTP 403 FORBIDDEN - …
```

Løsning: Verificér at `dbs.platform.client.api-key` er korrekt konfigureret og at nøglen er aktiv i DBS-platformen. Er nøglen udløbet, se [Fornyelse af API-nøgle](#fornyelse-af-api-nøgle).

### API rate limiting

Loggen viser:

```
ERROR - DBS Platform API error: HTTP 429 TOO_MANY_REQUESTS - …
```

Løsning: Sync forsøges automatisk igen ved næste cron-kørsel. Hvis problemet fortsætter, kontakt DBS.

### Delvis backfill (sync afbrudt undervejs)

Hvis sync fejler halvvejs (fx netværksfejl), gemmes intet timestamp. Ved næste kørsel prøves hele backfill-perioden igen. Allerede oprettede suppliers, systemer og oversights opdateres blot — synkroniseringen er idempotent.

### Ingen audits returneret

Loggen viser:

```
INFO  - Fetched 0 audits from DBS Platform API
INFO  - No audits to synchronize
```

Mulige årsager:

- `backfillFrom` er sat til en dato efter alle tilsyn
- API-nøglen er gyldig men tilknyttet en kommune uden tilsyn i perioden
- Kommunen har ikke publicerede tilsyn i DBS endnu

### Kitos-matching fejler for mange systemer

Hvis "without match" er højt i loggen, skyldes det at systemerne i DBS ikke har et `kitos_uuid`, eller at det ikke matcher nogen eksisterende aktiver i OS2compliance. Dette er forventeligt for systemer der ikke er oprettet via KITOS-integrationen.

## Nødprocedure: Genstart sync fra bunden

Hvis det er nødvendigt at køre sync helt forfra:

1. Slet sync-timestampet fra `settings`-tabellen: `DELETE FROM settings WHERE setting_key = 'dbs_platform_last_sync';`
2. Sæt `backfillFrom` til den ønskede startdato — ellers bruges `2026-01-01`
3. Ved næste cron-kørsel hentes alt fra den dato igen (idempotent)
