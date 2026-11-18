# API Reference

Base address: `https://your-event.example.com/api/v1`. Authentication, errors and conventions are in the [API Overview](API-Overview). All requests except `GET /openapi.json` need `Authorization: Bearer <key>`.

| Method and path | Scope | Purpose |
| --- | --- | --- |
| `GET /openapi.json` | none | OpenAPI description (public, no data) |
| `GET /ping` | any | Check the key |
| `GET /event` | `stats` | Event details and structure |
| `GET /availability` | `stats` | Free capacity, registration status |
| `GET /stats` | `stats` | Counts and sums |
| `GET /extras` | `stats` | Extras catalog with capacity left |
| `GET /bookings` | `bookings:read` | List bookings (filters, paging) |
| `GET /bookings/{ref}` | `bookings:read` | One booking |
| `POST /bookings` | `bookings:write` | Create a booking |
| `PATCH /bookings/{ref}` | `bookings:write` | Change a booking |
| `DELETE /bookings/{ref}` | `bookings:write` | Cancel a booking |
| `GET /export/bookings.csv`, `.json` | `bookings:read` | Export all bookings |
| `GET /export/extras.csv`, `.json` | `stats` | Totals per extra |
| `GET /export/accommodation.csv`, `.json` | `stats` | Room inventory and occupancy |

`bookings:read` includes `stats`.

## Event, availability, statistics, extras (no personal data)

### `GET /event`

```json
{
  "name": "Example Meet 2027", "shortName": "Example Meet", "organizer": "Example Club",
  "location": "Example Venue, Example City", "datesText": "13-16 May 2027",
  "mode": "overnight", "currency": "EUR", "languages": ["en", "fi"], "defaultLanguage": "en",
  "url": "https://your-event.example.com", "endDate": "2027-05-16",
  "days": [ { "key": "d1", "label": "Friday 14 May", "short": "Fri 14.5." } ],
  "accommodation": "period", "extraNights": [],
  "mealPackage": { "sub": "Meals during the event", "includes": ["Day 1: dinner"] }
}
```

`mode` is `overnight` or `day` (one-day event). The `key` values of `days` and `extraNights` are what you use in `visitorDays`, `extraNights` and `nights`.

### `GET /availability`

```json
{
  "registrationOpen": true, "registrationCloses": "2027-05-01",
  "rooms": [ { "roomId": "2S-W", "name": "Double room, window", "persons": 2, "free": 4, "price": 135, "freePerNight": { "d1": 4, "d2": 3 } } ],
  "camperSpotsLeft": 5, "tentSpotsLeft": 12, "singleBedsLeft": 0,
  "extras": [ { "id": "dinner", "name": "Saturday dinner", "price": 25, "left": 7, "…": "see GET /extras" } ]
}
```

`rooms[].roomId` is the id to use as `roomId` when booking. `free` is the number of whole rooms still open. In per-night mode `freePerNight` tells how many are free on each night.

### `GET /stats`

```json
{
  "generatedAt": "2027-03-01T09:00:00.000Z", "currency": "EUR",
  "bookings": { "total": 63, "active": 58, "cancelled": 5, "byStatus": { "CONFIRMED": 55, "CHECKED_IN": 3, "CANCELLED": 5 },
                "byType": { "room": 40, "tent": 8 }, "byCountry": { "FI": 41, "SE": 9 }, "checkedIn": 3, "createdLast24h": 4 },
  "payments": { "byStatus": { "PAID": 30, "UNPAID": 28 }, "expectedTotal": 9120, "paidTotal": 4500, "outstandingTotal": 4620 },
  "extras": [ { "id": "dinner", "name": "Saturday dinner", "qty": 44, "left": 6 } ],
  "accommodation": { "…": "same as GET /export/accommodation.json" }
}
```

`byType`, `byCountry` and the payment sums count **active** (not cancelled) bookings. `bookings.byStatus` counts all of them. Nothing in this answer identifies a person.

### `GET /extras`

```json
{ "data": [ { "id": "dinner", "name": "Saturday dinner", "description": "Three courses", "price": 25, "maxPerBooking": 3,
              "capacity": 50, "taken": 44, "left": 6, "signUpCloses": "2027-05-10", "enabled": true, "closed": false } ] }
```

`capacity` and `left` are `null` for unlimited extras.

## Listing and reading bookings

### `GET /bookings`

Bookings oldest first, 50 per page. Filters are optional and combinable:

| Parameter | Meaning |
| --- | --- |
| `status` | `CONFIRMED`, `CHECKED_IN`, `NEEDS_ATTENTION`, `CANCELLED` |
| `type` | `room`, `camper`, `tent`, `singlebed`, `dayvisitor` |
| `paymentStatus` | `UNPAID`, `PAID`, `WAIVED` |
| `roomId` | A room type id |
| `callsign`, `email`, `country` | Exact match, case-insensitive |
| `q` | Search in callsign, name and booking reference |
| `createdSince` | ISO date or time; bookings created at or after it |
| `activeOnly` | `true` leaves out cancelled bookings |
| `limit` | 1 to 200 (default 50) |
| `after` | The `nextAfter` of the previous page |

```json
{ "data": [ { "…": "bookings, see below" } ], "count": 50, "nextAfter": 118 }
```

`nextAfter` is `null` on the last page. To read everything, repeat the request with `after=<nextAfter>` until it is `null` (or use the export, below).

### The booking object

```json
{
  "ref": "OH2ABC-7", "createdAt": "2027-03-01T09:12:44.000Z",
  "callsign": "OH2ABC", "name": "Matti Meikäläinen", "email": "matti@example.com", "phone": "", "country": "FI",
  "type": "room", "roomId": "2S-W", "roomRef": "OH2ABC-7", "isPrimary": true, "soloRoom": false,
  "extraNights": [], "nights": [], "visitorDays": [],
  "fullBoard": true, "dietary": "", "shirtSize": "L",
  "totalPrice": 183, "currency": "EUR", "priceBreakdown": "Double room … ",
  "status": "CONFIRMED", "paymentStatus": "UNPAID", "paidAt": null,
  "roomNumber": "", "orgComment": "", "publishConsent": true, "isOrganizer": false, "freeText": "", "language": "fi",
  "extras": [ { "id": "dinner", "name": "Saturday dinner", "qty": 2, "unitPrice": 25 } ]
}
```

| Field | Notes |
| --- | --- |
| `ref` | Booking reference, unique |
| `type` | `room`, `camper`, `tent`, `singlebed`, `dayvisitor` |
| `roomRef` | Reference of the primary booking of the room or spot (equal to `ref` for the primary booker) |
| `isPrimary` | Primary booker of the room or spot |
| `extraNights`, `nights`, `visitorDays` | Lists of keys from `GET /event`. `nights` is only used in per-night mode (empty = all nights) |
| `status` | `CONFIRMED`, `CHECKED_IN`, `NEEDS_ATTENTION`, `CANCELLED` |
| `paymentStatus` | `UNPAID`, `PAID`, `WAIVED`; `paidAt` is set when paid |
| `publishConsent` | May appear on the public "Who's coming?" list |
| `priceBreakdown` | Human-readable calculation, in the event's default language |
| `extras[].unitPrice` | Price per unit when the booking was made |

### `GET /bookings/{ref}`

Returns one booking object, or `404 not_found`.

## Exports

One call, the whole result, no paging. Append `.csv` or `.json`. CSV is UTF-8 with a byte-order mark so Excel opens it correctly, and cells that spreadsheets could run as formulas are neutralized.

| Export | Scope | Content |
| --- | --- | --- |
| `/export/bookings.csv` / `.json` | `bookings:read` | All bookings, cancelled ones too unless `activeOnly=true`; the same filters as the list. In CSV the extras are one column (`dinner x2`) and lists are space-separated. JSON: `{ "count": n, "data": [ … ] }` |
| `/export/extras.csv` / `.json` | `stats` | Per extra: `id`, `name`, `qty`, `bookings`, `revenue` (active bookings). JSON: `{ "currency": "EUR", "data": [ … ] }` |
| `/export/accommodation.csv` / `.json` | `stats` | One row per room type (`kind` = `room`) with `unitsTotal`, `unitsBooked`, `bedsTotal`, `bedsUsed`, `price` and `booked_<night>` columns, plus rows for camper, tent and single-bed spots |

The downloaded file name is `bookings-<event>-<date>.csv` and so on.

## Creating bookings

### `POST /bookings` (`bookings:write`)

Applies **exactly the rules of the booking form**: registration window, availability, per-night rooms, extras with capacity and deadlines, pricing, and the one-active-booking-per-callsign rule. Answer: `201` with the booking object, including the calculated price. By default the guest gets the normal confirmation email (and SMS if enabled) and the organizer a notification.

```bash
curl -X POST $BASE/bookings \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: shop-order-1001" \
  -d '{
    "callsign": "OH2ABC", "name": "Matti Meikäläinen", "email": "matti@example.com", "country": "FI",
    "type": "room", "roomId": "2S-W", "fullBoard": true,
    "extras": [ { "id": "dinner", "qty": 2 } ],
    "language": "fi", "publishConsent": true, "privacyAck": true
  }'
```

| Field | Required | Notes |
| --- | --- | --- |
| `callsign` | yes | 3 to 20 characters: letters, digits, `/` and `-`. Converted to upper case. |
| `name` | yes | At least 2 characters |
| `email` | yes | A valid address |
| `type` | yes | `room`, `camper`, `tent`, `singlebed`, `dayvisitor`, `vendor`. Only the types of the switched-on event modules are accepted (see `modules` in `GET /event`). `vendor` needs at least one vendor space in `extras`; its `callsign` is optional. |
| `tickets` | no | List of names that get an entry ticket besides the contact person (max 20); kept when the booking has a vendor space. Vendor spaces take a `note` in `extras`. |
| `privacyAck` | yes | Must be `true`. States that the guest has accepted the privacy notice (`/privacy`); **the calling system is responsible for showing it**. |
| `phone`, `country`, `dietary`, `shirtSize`, `freeText` | no | Text. Angle brackets are removed. |
| `roomId` | for `room` | Room type id from `GET /availability` |
| `joinExisting`, `roomRef` | no | Join an existing room or camper van booking by its reference |
| `soloDouble` | no | Use a multi-person room alone, if the organizer allows it |
| `extraNights`, `nights` | no | Lists of keys from `GET /event` |
| `visitorDays` | for `dayvisitor` | Day keys from `GET /event`. In a one-day event all days are used automatically. |
| `fullBoard` | no | The meal package |
| `extras` | no | `[ { "id": "dinner", "qty": 2 } ]`, see `GET /extras` |
| `publishConsent` | no | May the callsign and first name appear on the public list. **Defaults to `false`.** |
| `language` | no | Language of the confirmation email (an enabled code). Default: the event's default language. |
| `paymentStatus` | no | `PAID` if the payment was already collected elsewhere, `WAIVED`, or `UNPAID`. Default: `UNPAID`, or `WAIVED` when the price is 0. |
| `sendNotifications` | no | `false` = this system sends no emails or SMS for this booking. Default `true`. |
| `displayCurrency` | no | Indicative extra currency, as in the form |
| `bypassToken` | no | Registration bypass token, if registration is closed |

Typical refusals: `409 exists` (the callsign already has an active booking), `409 noRooms` / `noRoomsNight` / `roomFullRef` / `noCamper` / `noTent` / `noSingle` / `addonFull` (nothing left), `403 registration_closed`, `422 privacy` / `email` / `type` and so on.

### Idempotency

Always send an `Idempotency-Key` header with `POST /bookings`: any unique string of up to 100 characters (letters, digits and `_ . : -`), for example your order number.

* The same key and body again → the **first answer is returned** again (header `Idempotent-Replayed: true`) and no second booking is made.
* The same key with a **different body** → `422 idempotency_mismatch`.
* The same key while the first request is still running → `409 request_in_progress`; wait a moment and retry.
* Keys are remembered for 24 hours per API key. Only successful answers are remembered; a failed request (for example a full room) can simply be sent again.

## Changing and cancelling bookings

### `PATCH /bookings/{ref}` (`bookings:write`)

Send only the fields to change. Changeable fields:

`callsign`, `name`, `email`, `phone`, `country`, `type`, `roomId`, `roomRef`, `isPrimary`, `extraNights`, `nights`, `visitorDays`, `fullBoard`, `dietary`, `status`, `roomNumber`, `orgComment`, `publishConsent`, `soloRoom`, `freeText`, `isOrganizer`, `paymentStatus`, `extras`.

Anything else (for example `totalPrice`) is refused with `400 unknown_field`. The price is recalculated when something that affects it changes. Like in the booking admin, a change is **not** checked against capacity: the caller decides. A change of `status` to `CANCELLED` is the same as `DELETE`. Add `"sendEmail": true` to also send the guest an update email (default: no).

```bash
# mark as paid
curl -X PATCH $BASE/bookings/OH2ABC-7 -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{ "paymentStatus": "PAID" }'

# change the extras: one dinner instead of two
curl -X PATCH $BASE/bookings/OH2ABC-7 -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{ "extras": [ { "id": "dinner", "qty": 1 } ] }'

# put the guest in a room and leave an internal note
curl -X PATCH $BASE/bookings/OH2ABC-7 -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{ "roomNumber": "214", "orgComment": "Arrives late on Friday" }'
```

`extras` replaces the whole list of chosen extras. The answer is the updated booking.

### `DELETE /bookings/{ref}` (`bookings:write`)

**Cancels** the booking: its status becomes `CANCELLED`, the capacity is free again and the callsign can book again. The booking stays in lists and exports. If the cancelled booking was the primary booker of a room, the other occupants are flagged `NEEDS_ATTENTION`, as in the booking admin. Cancelling twice is harmless. Add `?sendEmail=true` to notify the guest.

The API **cannot erase personal data**; the organizer does that in the booking admin ([Data Protection](Data-Protection)).

## Webhooks

Webhooks are configured on the setup page and described in [Webhooks](Webhooks).
