# Troubleshooting and FAQ

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Visitors see "Booking is not open yet" | The event details have not been saved yet. Log in to `/?setup=1` and save the **Event setup** card. |
| "Not logged in" or the panel stops loading | The session expired (12 hours). Sign in again. |
| Logins stop working for a while | 5 wrong passwords lock the account for 15 minutes; 10 failed attempts from one address block that address for 15 minutes. |
| The authenticator code is always wrong | Check that the phone's clock is set automatically. A code works only once. Use a recovery code, or ask a setup user for *Reset 2FA* ([Admin Accounts and 2FA](Admin-Accounts-and-2FA)). |
| Nobody can sign in any more | Run `docker compose exec app node scripts/admin-user.js list`, then `reset-2fa`, `unlock` or `invite <email> setup` for the account. |
| A red banner says defaults are in use | A `change-me-...` value is still in `.env`. Change it and restart the app ([Self-Hosting](Self-Hosting)). |
| Guests do not get emails | `SMTP_HOST` is empty or wrong. With SMTP disabled the app only writes the emails to its log. Failures are recorded in the event log as `email_failed`; the booking is saved either way. Check the spam folder. |
| Registration closed earlier or later than expected | Check the closing date and the `TZ` setting. Registration closes at 23:59 on that date in the server's time zone. |
| Prices look old | Existing bookings keep their stored price. Run **Recalculate prices** on the setup page. |
| Dashboard numbers are too high | Cancelled bookings are counted in the dashboard cards. |
| A guest cannot book: "callsign already has a booking" | A callsign can have only one active booking. Cancel the old one (it then frees the callsign) or edit it. |
| A guest cannot join a room | The room is full, the primary booker booked it as a solo room, or (in per-night mode) the nights do not match. Check the room in the bookings table. |
| The single-bed option is not shown | It is only shown when all single rooms are full, a multi-person room has a free bed that is not marked solo, and the single-bed slots under Pricing are above 0. |
| I changed `POSTGRES_PASSWORD` and the database refuses the new one | PostgreSQL reads it only when the data volume is created. Change it with `ALTER USER`, or recreate the volume (`docker compose down -v` **deletes the data**). |

Logs: `docker compose logs -f app` for the application (Docker), or the terminal running Node.

### API problems

| Answer | Meaning and fix |
| --- | --- |
| `403 api_disabled` | The API is off. Switch it on in Event setup, group *Integrations*. |
| `401 invalid_key` | Missing header, a typo, a revoked or expired key. Send `Authorization: Bearer ebk_...`. Keys cannot be shown again: create a new one. |
| `403 insufficient_scope` | The key lacks the permission for that endpoint. See [API Overview](API-Overview#step-2-create-a-key). |
| `409 exists` on `POST /bookings` | That callsign already has an active booking. |
| `422 privacy` | `privacyAck` must be `true`. |
| `422 idempotency_mismatch` | The same `Idempotency-Key` was used with a different body. Use a new key for a new booking. |
| `429` | Too many requests. Slow down; the default limit is 300 per minute per key. |
| Webhook shows "answered HTTP 4xx/5xx" | Your receiver refused the message. The *Log* button shows the answer. Check the signature code uses the raw body. |
| Webhook shows "private network" | The address resolves to a private network. Use a public `https://` address ([Webhooks](Webhooks#rules-for-addresses)). |
| Webhook signature does not match | You must sign the raw body bytes, with the timestamp from the header and a dot in between (`"<t>.<body>"`), using the secret of that webhook. A secret that was replaced with *New secret* no longer works. |

## FAQ

**Is it only for radio amateurs?** No. Callsign is a required field today, but the system is event-neutral and works for any event where guests have a callsign or ID. Making the callsign optional is on the wish list.

**Can I run several events?** The application is single-event: one database is one event. Run one instance per event, or order [hosted events](Hosted-Service), where each event gets its own instance.

**Can guests pay online?** Not through the booking system yet. Show payment instructions under *How guests pay* and mark bookings paid in the booking admin or through the [API](API-Reference).

**Which languages are supported?** Twenty, see [Languages](Languages). Russian and Belarusian are deliberately not supported.

**Who sees the personal data?** Everyone with an admin or setup account, and the API keys you create with the `bookings:read` or `bookings:write` permissions. Guests see only the opt-in "Who's coming?" list (callsign and first name).

**How do I give a helper access without letting them break the event?** Invite them with the **Booking admin** role (*Admin users* card on the setup page). That role cannot change the event setup, prices or the API.

**How do I let someone register after the deadline?** Give them the bypass link from the registration settings, or move the closing date.

**How do I move a guest to another room type or a camper van?** Edit the booking → *Change accommodation*; the dialog shows the price difference ([Managing Bookings](Managing-Bookings)).

**How do I erase everything after the event?** Setup page → *Data protection and event shutdown* ([Data Protection](Data-Protection)). Then delete backups and exports yourself.

**How long is the data kept?** Until you erase it. The software warns when the retention deadline (last day of the event plus 30 days by default) approaches. On hosted events the platform erases the instance 30 days after the event end date automatically.

**Can I use my own domain on a hosted event?** Yes, for an extra fee, if you own or administer the domain ([Hosted Service](Hosted-Service#own-domain-optional-extra-fee)).

**Where do I report a bug or suggest a feature?** Open an issue at <https://github.com/OH2LAK/event-booking-system/issues>. For translation corrections, a pull request is the easiest ([Languages](Languages)).
