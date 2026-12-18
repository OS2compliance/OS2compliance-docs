---
title: DBS Platform
layout: default
parent: Integrations
has_children: false
---
# DBS Platform — Driftsguide
Denne guide beskriver udrulning af den nye DBS-integration (v2) pr. kommune.

Er I kommune og skal oprette integrationen eller forny API-nøglen? Se [vejledningen til opsætning i DBS Platformen](#vejledning-opsætning-af-servicemodul-der-giver-integrationer-med-dbs-platformen).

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

## Vejledning: Opsætning af servicemodul der giver integrationer med DBS Platformen

Denne vejledning beskriver, hvordan der oprettes adgang til servicemoduler med integration til DBS Platformen.

### Forudsætninger

Inden brugeren går i gang, skal følgende være på plads:

- Der er indgået aftale om adgang til et servicemodul med DBS-integration.
- Kommunen har modtaget aftalemail med aftale-id. For at kunne oprette en integration på DBS Platformen skal dette id anvendes.
- Brugeren, som skal oprette integrationen, er blevet tildelt rollen som Systemintegrator på DBS Platformen.

### Trin-for-trin guide til opsætning af API-integration

1. Modtag aftalemail med aftale-id:

   Kommunen modtager en mail med oplysninger om servicemodulet samt et unikt aftale-id. Gem dette aftale-id — det skal bruges senere i oprettelsen.

2. Tildel rollen Systemintegrator til relevant bruger:

   For at få adgang til integrationssiden i DBS Platformen skal en bruger tildeles rollen Systemintegrator. Dette skal tildeles til brugeren via Fælleskommunal Adgangsstyring.

3. Log ind på DBS Platformen:

   Brugeren med rollen Systemintegrator logger ind på [DBSPlatformen.dk](https://dbsplatformen.dk).

4. Navigér til Integrationer:

   Klik på tandhjulsikonet (Administration) i øverste højre hjørne af skærmen. Vælg herefter menupunktet Integrationer i menuen.

5. Opret en ny integration:

   På siden Integrationer klikker brugeren på den blå knap Opret integration. Brugeren skal herefter udfylde følgende felter:

   - Navn: Giv integrationen et beskrivende navn, så den er nem at genkende på listen.
   - Nøglens gyldighed: Angiv, hvor længe API-nøglen til integrationen skal være aktiv.

   Anbefaling: Vælg den maksimale gyldighedsperiode, som DBS Platformen giver mulighed for. API-nøglen udløber ved periodens afslutning og skal derefter erstattes af en ny nøgle, for at integrationen fortsat kan modtage data. Det anbefales derfor at oprette en opgave i OS2compliance omkring opdatering af API-nøglen.

   Når brugeren har angivet navn og periode til integrationen, kan brugeren trykke på Næste. Herefter skal brugeren udfylde følgende:

   - Aftale-id: Indtast det aftale-id, som kommunen modtog i aftalemailen.

   Klik Opret integration for at gå til næste trin.

6. Kopiér din API-nøgle:

   API-nøglen er nu oprettet. Kopiér den med det samme og opbevar den sikkert — f.eks. i kommunens adgangskodeadministrator eller send den til den tekniker, der skal bruge den.

   API-nøglen vises kun én gang og kan ikke genskabes. Hvis brugeren ikke kopierer den nu, skal brugeren slette integrationen og oprette en ny.

   API-nøglen bruges til at give adgang til DBS Platformen og tilgå data.

   API-nøglen er fortrolig og må ikke deles med andre organisationer.

7. Bekræft at integrationen er oprettet og aktiveret:

   Den nyoprettede integration fremgår nu på listen over aktive integrationer på siden. Integrationen er hermed oprettet og klar til brug.

8. Dokumentation for API'et:

   API-dokumentationen findes på [DBS Platformens Swagger-side](https://api.dbsplatformen.dk/swagger). Kontakt [info@nibis.dk](mailto:info@nibis.dk) for at få udleveret loginoplysninger.

### Når integrationens API-nøgle udløber

API-nøglen har en tidsbegrænset gyldighed af sikkerhedshensyn. Når nøglen udløber, kan integrationen ikke længere hente data fra DBS Platformen, før en ny API-nøgle er oprettet og taget i brug.

Sådan gør I, når API-nøglen udløber:

1. Log på DBS Platformen med en bruger, der har rollen Systemintegrator, og gå til Administration → Integrationer.
2. Klik på Opret integration, og gennemfør oprettelsen som beskrevet i trin 5–6 i denne vejledning. Brug det eksisterende aftale-id fra den oprindelige aftalemail. Der skal ikke indgås en ny aftale.
3. Vælg igen den maksimale mulige gyldighedsperiode for den nye API-nøgle.
4. Kopiér den nye API-nøgle, når den vises, og send den til Digital Identity, så nøglen kan opdateres i integrationen til OS2compliance.
5. Kontrollér efter opdateringen, at integrationen igen modtager data som forventet.

Den udløbne API-nøgle er allerede deaktiveret og kræver ingen yderligere handling i DBS Platformen.

### Opret en påmindelse i OS2compliance

Vi anbefaler, at I ved oprettelse eller fornyelse af API-nøglen opretter en opgave i OS2compliance med en ansvarlig og en frist før nøglens udløbsdato, eksempelvis 14 dage før. Opgaven skal minde den ansvarlige om at oprette en ny integration og fremsende den nye API-nøgle sikkert til Digital Identity.

Bemærk: DBS Platformen udsender ifølge Word-vejledningen ikke en påmindelse før udløb. Leverandøren har oplyst, at en funktion til varsling er på deres udviklingsliste, men uden en fast dato.
