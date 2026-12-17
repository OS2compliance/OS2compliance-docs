---
title: Authentication
layout: default
parent: API
nav_order: 1
---

# Authentication

The OS2compliance API uses a simple **API key** scheme. Every request to a path
under `/api/` must carry a valid key in a custom HTTP header named `ApiKey`.

```
ApiKey: <your-api-key>
```

> **Why a custom header and not `Authorization`?** OS2compliance authenticates
> interactive users with SAML, and the SAML filter does not play well with the
> standard `Authorization` header. The API therefore uses the dedicated `ApiKey`
> header instead.

## Example request

```bash
curl https://<your-os2compliance-host>/api/v1/assets \
  -H "ApiKey: 3f9a1c7e-2b44-4e90-9c1a-7d2f5b8e0a16"
```

## API keys

Each API key represents one integrating system. What the key creates or changes
is shown as created and last changed by the key's name (`createdBy`,
`updatedBy`), and fields it maintains on an asset are marked with its name and
icon (see [fields maintained by another system](assets#fields-maintained-by-another-system)).

An administrator manages the keys under **Administration > Integrationer**:

| Action | Effect |
|---|---|
| Create | Give the system a name, optionally an icon and read-only access. The key is shown once — copy it then |
| Edit | Change the name, icon, read-only access, or block the key |
| Block | The key is rejected with `403`. Fields it maintains on assets stay locked |
| Renew | Issues a new key, shown once. The old key stops working at once. Maintained fields stay locked |
| Delete | The key stops working and the fields it maintained are released |

The icon must be a PNG or JPEG file of at most 256 KB.

Treat the key as a secret: store it securely and do not commit it to source
control or share it in plain text.

## Read-only keys

A read-only key may only call `GET`, `HEAD` and `OPTIONS`. Any other method is
rejected with `403 Forbidden` — `ApiKey is read-only`.

## Acting on behalf of a user

Send the `On-Behalf-Of` header with a user's `userId` (e.g. `kbp`) to make
changes in that user's name instead of the key's:

```bash
curl -X PUT https://<your-os2compliance-host>/api/v1/assets/1 \
  -H "ApiKey: 3f9a1c7e-2b44-4e90-9c1a-7d2f5b8e0a16" \
  -H "On-Behalf-Of: kbp" \
  -H "Content-Type: application/json" \
  -d @asset.json
```

The change is recorded as made by the user, and the audit log shows it as made
by the user via the key. On a write, the `userId` must belong to an active
user, or the request is rejected with `403`. On a read, an unknown `userId` is
ignored.

## Permissions

A valid key is not scoped to individual resources — it may call any of the
documented endpoints, limited only by read-only access.

## Failure responses

| Situation | Response |
|---|---|
| `ApiKey` header missing | `401 Unauthorized` — `Invalid ApiKey header` |
| `ApiKey` header present but not recognised | `401 Unauthorized` — `Invalid ApiKey header` |
| Key is blocked | `403 Forbidden` — `ApiKey is blocked` |
| Read-only key on a method other than `GET`, `HEAD`, `OPTIONS` | `403 Forbidden` — `ApiKey is read-only` |
| `On-Behalf-Of` on a write names no active user | `403 Forbidden` — `On-Behalf-Of is not an active user` |

Invalid attempts are logged on the server. If you receive a `401` even though
you believe the key is correct, verify that the header name is exactly `ApiKey`
(case-insensitive) and that the key has not been renewed.
