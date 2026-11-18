# API Overview

Other systems (accounting, a club register, your own website or web shop) can read counts and bookings, export data, and create, change or cancel bookings through a REST API. They can also be told about changes by [signed webhooks](Webhooks) instead of asking again and again.

* Reference of every endpoint and field: [API Reference](API-Reference)
* Copy-and-paste examples (curl, Python, Node.js, Google Sheets): [API Examples](API-Examples)
* Machine-readable description (OpenAPI 3): `GET /api/v1/openapi.json` on your event, and [`docs/openapi.json`](https://github.com/OH2LAK/event-booking-system/blob/main/docs/openapi.json) in the repository. Import it into Postman, Insomnia or a code generator.
* The repository also holds [`docs/API.md`](https://github.com/OH2LAK/event-booking-system/blob/main/docs/API.md), the same documentation in one file.

Examples use `https://your-event.example.com` for the address of the booking site. For a hosted event that is `https://<name>.hamradio-events.com` (or your own domain).

## What you can do

| Goal | Permission (scope) | Endpoints |
| --- | --- | --- |
| Show free places or counts on a website or dashboard, without personal data | `stats` | `/availability`, `/stats`, `/extras`, `/event` |
| Pull the guest list into accounting or a spreadsheet | `bookings:read` | `/bookings`, `/export/bookings.csv` |
| Take bookings from another system (a web shop, a club member portal) | `bookings:write` | `POST /bookings` |
| Mark bookings paid when the money arrives, change a booking, cancel | `bookings:write` | `PATCH` and `DELETE /bookings/{ref}` |
| Keep another system in sync without polling | (webhooks, set up in the setup page) | [Webhooks](Webhooks) |

## Step 1: switch the API on

The API is **off by default**, also on hosted events. On the setup page (`/?setup=1`): **Event setup** → group **Integrations** → *API for other systems* = **On** → save. While it is off every request is answered `403 api_disabled`.

## Step 2: create a key

Further down the setup page, the **API and webhooks** card: *Create a key*. Give it a **name** (the system that will use it), tick the **permissions** it needs and optionally set a validity in days. Press *Create key* and **copy the key now**. It looks like `ebk_…` and is shown only once; the server stores just a hash. If it is lost, revoke it and create a new one.

| Permission | Allows |
| --- | --- |
| `stats` | Counts, availability, extras, event details, and the extras and accommodation exports. **No personal data.** |
| `bookings:read` | Everything in `stats`, plus listing, reading and exporting bookings (names, emails, phone numbers ...). |
| `bookings:write` | Creating, changing and cancelling bookings. It does not allow reading other people's bookings. |

**Good practice:** one key per system with only the permissions it needs; revoke keys that are no longer used; never put a key in a web page's JavaScript (the API sends no CORS headers on purpose, and anything in a page is public). The key list shows when each key was last used and how many requests it has made. Changes made with a key, and refused attempts, are written to the event log.

## Step 3: send a request

Send the key as a bearer token:

```bash
export BASE=https://your-event.example.com/api/v1
export KEY=ebk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

curl -H "Authorization: Bearer $KEY" $BASE/ping
```

```json
{ "ok": true, "event": "Example Meet", "key": "accounting", "scopes": ["bookings:read"], "time": "2027-03-01T09:00:00.000Z" }
```

If you get that answer, the API is on and the key works. Next try `$BASE/availability` or `$BASE/stats`.

## Conventions

* JSON in and out (`Content-Type: application/json`), except CSV exports. Field names are `camelCase`.
* Times are ISO 8601 in UTC. Money amounts are numbers in the event's native currency (`currency` is in every booking).
* A booking is identified by its **reference**, for example `OH2ABC-7`.
* Lists are paged: `limit` (up to 200) and `after` with the `nextAfter` value of the previous page.

### Errors

Errors always look like this, with an HTTP status that says what kind of problem it is:

```json
{ "error": { "code": "exists", "message": "A booking for OH2ABC already exists." } }
```

| Status | Meaning |
| --- | --- |
| 400 | Malformed request: `invalid_json`, `invalid_body`, `unknown_field`, `invalid_parameter`, `no_changes`, `too_large` (bodies are limited to 100 kB) |
| 401 | Missing, wrong, expired or revoked key (`invalid_key`) |
| 403 | The API is off (`api_disabled`), the key lacks the permission (`insufficient_scope`), or registration is closed (`registration_closed`) |
| 404 | No such booking or path (`not_found`) |
| 409 | Not possible right now: the callsign already has a booking (`exists`), something is full (`noRooms`, `noRoomsNight`, `roomFullRef`, `noCamper`, `noTent`, `noSingle`, `addonFull`), or `idempotency_conflict`, `request_in_progress` |
| 422 | The input is not acceptable (for example `privacy`, `email`, `type`, `idempotency_mismatch`); the message explains it |
| 429 | Too many requests (300 per minute per key by default; `API_RATE_PER_MINUTE` in `.env`), or too many failed key attempts from one address. Wait for the `Retry-After` seconds. |

The `message` of a refused booking is in the language of the request's `language` field (the event's default if none), the same text a guest would see.

### Retrying safely

* `GET` requests can always be repeated.
* For `POST /bookings` always send an **`Idempotency-Key`** so that a retry after a timeout never creates a second booking ([API Reference](API-Reference#idempotency)).
* `PATCH` is safe to repeat: it sets fields to values. `DELETE` (cancel) is safe to repeat too.
* Retry `429` and `5xx` answers with growing pauses. Do not retry `4xx` answers unchanged.

## Privacy

Only keys with `bookings:read` (and `bookings:write` for what they send and change) see personal data. Use `stats` where counts are enough. Webhooks with full booking data send personal data to the address you entered, so record those receivers in your privacy documentation. See [Data Protection](Data-Protection). Event shutdown revokes all keys and switches all webhooks off.
