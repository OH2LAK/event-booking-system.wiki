# Admin Accounts and Two-Factor Authentication

Everyone who administers an event has a **named account** with a password and a **required second factor**. There are no shared admin passwords.

## Roles

| Role | Opens | Can do |
|---|---|---|
| **Booking admin** | `/?admin=1` and `/report` | Bookings, edits, registration open/close, check-in, reports, CSV. Cannot change the event setup. |
| **Event setup** | `/?setup=1` (and everything a booking admin can) | Event details, prices, rooms, translations, API keys and webhooks, admin users, data protection, event shutdown. |

Give the booking admin role to the registration team and the setup role to one or two people.

## First-time setup

On a fresh system the first visit to `/?setup=1` asks for the **setup code**, your name, email and a password (at least 12 characters).

* Self-hosted: the setup code is `SETUP_PASSWORD` in `.env`. If it is empty or still a `change-me` placeholder, the app generates a random code at startup and prints it in the log (`docker compose logs app`), so a default `.env` is never a way in.
* Hosted: it is in the welcome email, and your account must use the email address of your order.

The code only creates the first account. After that it opens nothing, so you can ignore or change it.

## Two-factor authentication

Right after the first sign-in you choose how to confirm sign-ins. You can add more methods later.

| Method | Notes |
|---|---|
| **Authenticator app** (recommended) | Scan the QR code with Aegis, Google or Microsoft Authenticator, 1Password or similar. Each code works once. |
| **Passkey** | Fingerprint, face, screen lock or a security key. Phishing-resistant. Registered for the address of the site, so a passkey made on `event.hamradio-events.com` does not work on your own domain. |
| **Email code** | A 6-digit code to your account email, valid 10 minutes. Needs working SMTP. The weakest option: best as a backup. |
| **Recovery codes** | 10 single-use codes shown once after the first setup. Store them in a password manager. |

At least one second factor must always stay enabled.

## Signing in

Email and password first, then the second factor. Sessions last 12 hours. The report and check-in page uses the same sign-in.

Protection against guessing: 5 wrong second-factor codes end the attempt, 5 wrong passwords lock the account for 15 minutes, and 10 failed attempts from one address block that address for 15 minutes.

## My account and security

The first card on every admin page lets you:

* change your password (other devices are signed out),
* add or remove an authenticator app, passkey or email code (asks for your password),
* make new recovery codes (the old ones stop working),
* sign out your other devices.

## Admin users (setup page)

The **Admin users** card:

| Action | What it does |
|---|---|
| Create invitation | Email, name and role. The person is emailed a link (valid 7 days) and you also see it to send yourself. They choose a password and set up 2FA. |
| Role | Changing it signs the person out. You cannot change your own role. |
| Disable / Enable | Blocks sign-in and signs the person out at once. |
| Reset 2FA | For a lost phone: removes every second factor. They sign in with the password and enrol again. |
| Delete | Removes the account. There is always at least one active setup account. |

## Forgot the password or lost the phone

* **Forgot the password:** "Forgot password?" on the sign-in form emails a link (valid one hour). The second factor stays the same.
* **Lost the phone, have recovery codes:** sign in with a recovery code, then add a new second factor in *My account and security*.
* **Lost everything:** another setup user opens *Admin users → Reset 2FA* for you.
* **Nobody can sign in:** whoever runs the server can use the emergency tool:

```bash
docker compose exec app node scripts/admin-user.js list
docker compose exec app node scripts/admin-user.js reset-2fa you@example.org
docker compose exec app node scripts/admin-user.js unlock you@example.org
docker compose exec app node scripts/admin-user.js invite you@example.org setup   # prints a one-time link
```

## Upgrading from the old shared passwords

Earlier versions used `ADMIN_PASSWORD` and `SETUP_PASSWORD` as shared logins. After upgrading, those no longer sign anyone in: open `/?setup=1`, enter the setup code (`SETUP_PASSWORD`) and create the first account, then invite your team. `ADMIN_PASSWORD` can be removed from `.env`.

## What is stored

Email, name and role, a scrypt password hash, the authenticator secret (encrypted with a key derived from `SESSION_SECRET`), hashed recovery codes and passkey public keys. Sign-ins, failures and account changes are written to the event log with email and IP address; the log is emptied at event shutdown. Changing `SESSION_SECRET` makes registered authenticator apps unusable: reset 2FA for the accounts afterwards.

See also: [Self-Hosting](Self-Hosting), [Hosted Service](Hosted-Service), [Data Protection](Data-Protection).
