# Quick Start

The fastest way to see the system is the public demo at <https://demo.hamradio-events.com>. Anyone can book, change prices or delete the whole event there: the demo rebuilds itself every night and after a quiet period. It sends no email and uses fictional data only. The booking admin and setup passwords are shown in the banner on the demo pages.

## Run it on your own computer

You need Docker. Everything below uses fictional demo data.

```bash
git clone https://github.com/OH2LAK/event-booking-system.git
cd event-booking-system
cp .env.example .env            # the passwords in it are placeholders, fine for a local try-out
docker compose up --build -d
docker compose exec app npm run seed-demo
```

Then open:

| Address | What you see | Sign-in |
| --- | --- | --- |
| <http://localhost:3000> | What guests see | none |
| <http://localhost:3000/?admin=1> | Booking admin | `ADMIN_PASSWORD` |
| <http://localhost:3000/?setup=1> | Event setup | `SETUP_PASSWORD` |
| <http://localhost:3000/report> | Report and check-in tool | `ADMIN_PASSWORD` |

The data lives in the `pgdata` Docker volume. To start your own event instead of the demo, skip the last command and fill in your event on the setup page ([First Event Setup](First-Event-Setup)).

`npm run seed-demo` only works on an **empty** database; it refuses to run otherwise (use `--force` to add the demo rows anyway).

## The four parts

| Part | Address | For | Password |
| --- | --- | --- | --- |
| Guest pages | `/`, `/?public=1` (who is coming) | Participants | none |
| Booking admin | `/?admin=1` | Everyone who handles bookings | admin account + 2FA |
| Event setup | `/?setup=1` | The one or two people who configure the event | setup account + 2FA |
| Report and check-in | `/report` | The team at the venue | admin account + 2FA |

Every admin has a named account with a password and a required second factor. A booking admin account cannot change the event setup, so it can be given to the whole registration team. See [Admin Accounts and 2FA](Admin-Accounts-and-2FA).

## Before you put it on the internet

Change every `change-me-...` value in `.env`, and put HTTPS in front of the app. See [Self-Hosting](Self-Hosting).
