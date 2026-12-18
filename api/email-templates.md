---
title: Email templates
layout: default
parent: API
nav_order: 19
---

# Email templates

Base path: `/api/v1/email-templates`

An email template (mailskabelon) is the subject and text of one of the mails
OS2compliance sends. There is one template per type of mail; templates cannot
be created or deleted, only changed.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/email-templates` | List all templates |
| `GET` | `/api/v1/email-templates/{type}` | Fetch the template of a type |
| `PUT` | `/api/v1/email-templates/{type}` | Update the template of a type |

`{type}` is one of the [types](#types-and-placeholders), e.g. `TASK_REMINDER`.

### List

`GET /api/v1/email-templates` — one template per type. Not paged: the response
is a plain array. A template nobody has changed has the text that comes with
OS2compliance. `200 OK` · `401 Unauthorized`.

### Fetch

`GET /api/v1/email-templates/{type}` — `200 OK` · `400 Bad Request` (unknown
type) · `401 Unauthorized`.

### Update

`PUT /api/v1/email-templates/{type}` — body
`{ "title": "...", "message": "...", "enabled": true }`, all three
**required**; they replace the current values. Templates have no `version`, so
the last update wins.

- Characters the database cannot store — those outside the Basic Multilingual
  Plane, such as emojis — are replaced with `�` (U+FFFD).
- Images are uploaded in the user interface, not through the API. An image is
  an `<img>` tag in `message`; send it back unchanged to keep it.

`204 No Content` · `400 Bad Request` (missing field or unknown type) ·
`401 Unauthorized`.

---

## The `EmailTemplate` object

| Field | Type | Notes |
|---|---|---|
| `type` | enum | Read-only. See [types](#types-and-placeholders) |
| `description` | string | Read-only. When the mail is sent, in Danish |
| `title` | string | **Required** on update. The subject of the mail |
| `message` | string | **Required** on update. The text of the mail as HTML |
| `enabled` | boolean | **Required** on update. Whether the mail is sent |
| `placeholders` | array of `{ placeholder, description }` | Read-only. The placeholders this template can use |

### Example — fetch response

```json
{
  "type": "TASK_REMINDER",
  "description": "Påmindelse om en opgaves deadline",
  "title": "Deadline Notifikation",
  "message": "<p>Kære {modtager}</p><p>Din opgave {objekt} har deadline om {dage} dag(e).</p><p>Du kan finde opgaven her: {link}</p>",
  "enabled": true,
  "placeholders": [
    { "placeholder": "{modtager}", "description": "Navnet på modtageren" },
    { "placeholder": "{link}", "description": "Link til en relevant side" },
    { "placeholder": "{objekt}", "description": "Navnet på objektet, det drejer sig om" },
    { "placeholder": "{dage}", "description": "Antal dage til deadline" }
  ]
}
```

---

## Types and placeholders

A placeholder in the title or the message is replaced when the mail is sent.
Each type supports the placeholders listed in its `placeholders`:

| Type | Mail | Placeholders |
|---|---|---|
| `RISK_REMINDER` | Reminder to fill in a risk assessment | `{modtager}`, `{link}`, `{objekt}` |
| `TASK_RESPONSIBLE` | A user is made responsible for a new task | `{modtager}`, `{link}`, `{objekt}` |
| `RISK_REPORT` | A risk assessment report is sent | `{modtager}`, `{objekt}`, `{besked}`, `{afsender}` |
| `RISK_REPORT_TO_SIGN` | A risk assessment report is sent for signing | `{modtager}`, `{link}`, `{objekt}`, `{besked}`, `{afsender}` |
| `TASK_REMINDER` | Reminder of a task's deadline | `{modtager}`, `{link}`, `{objekt}`, `{dage}` |
| `INACTIVE_USERS` | Responsible users have become inactive | `{link}`, `{brugere}` |
| `DPIA_REPORT` | A DPIA report is sent | `{modtager}`, `{objekt}`, `{besked}`, `{afsender}` |
| `DPIA_REPORT_TO_SIGN` | A DPIA report is sent for signing | `{modtager}`, `{link}`, `{objekt}`, `{besked}`, `{afsender}` |
| `ASSET_SYSTEM_CREATED` | A system was created automatically | `{objekt}`, `{ekstern_id}`, `{link}`, `{tidspunkt}` |
| `ASSET_SYSTEM_DEACTIVATED` | A system was made inactive automatically | `{objekt}`, `{ekstern_id}`, `{link}`, `{tidspunkt}` |
| `ASSET_INACTIVATED_TASKS` | An asset was made inactive; sent to the responsible users of its open tasks | `{modtager}`, `{objekt}`, `{link}`, `{opgaver}` |

| Placeholder | Replaced with |
|---|---|
| `{modtager}` | The name of the recipient |
| `{objekt}` | The name of the object the mail is about |
| `{link}` | A link to a relevant page |
| `{besked}` | The message from the sender |
| `{afsender}` | The name of the user who sends the mail |
| `{dage}` | The number of days until the deadline |
| `{brugere}` | The users the mail is about |
| `{ekstern_id}` | The system's external identifier, if any |
| `{tidspunkt}` | When the event happened |
| `{opgaver}` | The tasks, with title, deadline and link |
