# Self-Hosting

The system is one Node.js application plus a PostgreSQL database. Docker Compose starts both. The database schema is applied automatically when the app starts and every statement is idempotent, so upgrading means pulling the new code and restarting.

## Install

```bash
git clone https://github.com/OH2LAK/event-booking-system.git
cd event-booking-system
cp .env.example .env     # then edit it, see below
docker compose up --build -d
```

Open `/?setup=1`, enter the setup code (`SETUP_PASSWORD`, or the code printed by `docker compose logs app` when you kept the placeholder), create the first account, set up two-factor authentication and follow [First Event Setup](First-Event-Setup). See [Admin Accounts and 2FA](Admin-Accounts-and-2FA). Until the event details are saved, visitors only see a "booking is not open yet" page.

## Change the default passwords

`.env.example` ships with placeholder defaults (`change-me-...`) so the stack starts out of the box. They are public knowledge. Change all of them before the app is reachable from the internet:

| Variable | What it protects |
| --- | --- |
| `SETUP_PASSWORD` | The first-time setup code: lets you create the first Event setup account, nothing else. If empty or a `change-me` placeholder, a random code is printed in the log at startup. |
| `SESSION_SECRET` | Key for encrypting authenticator-app secrets. Generate one with `openssl rand -hex 32`. Changing it later means resetting 2FA. |
| `POSTGRES_PASSWORD` | Database password. |
| `SMTP_PASS` | Mail server login. |

While any default is still in use the app prints a warning at startup and shows a red banner on the admin and setup pages.

PostgreSQL only reads `POSTGRES_PASSWORD` when the data volume is first created. If you change it later, either remove the volume (`docker compose down -v`, **this deletes the data**) or change it inside the database with `ALTER USER`.

To change a secret later: edit `.env` and run `docker compose up -d` so the container re-reads it. Admin passwords are changed in the admin page under *My account and security*; changing `SESSION_SECRET` makes registered authenticator apps unusable (reset 2FA afterwards).

## Make it reachable

The app listens on port 3000 (`PORT` in `.env`). Docker Compose publishes it on all interfaces, so `http://<server-ip>:3000` works on the local network once the firewall allows it. For the internet, the usual setup is:

1. Point a DNS name at your server.
2. Put a reverse proxy with HTTPS in front of the app (Caddy, nginx or Traefik), forwarding to `localhost:3000`.
3. Set `PUBLIC_URL` in `.env` to the public address, for example `https://booking.example.org`. It is used for join links in emails and in the API documentation.
4. Do not publish PostgreSQL: the `db` service has no published port, keep it that way.
5. To make the app reachable only through a proxy on the same host, change the port line in `docker-compose.yml` to `"127.0.0.1:${PORT:-3000}:3000"`.

Docker-published ports can bypass `ufw` rules; see the [Docker firewall documentation](https://docs.docker.com/engine/network/packet-filtering-firewalls/). A minimal Caddy setup is a one-line `booking.example.org { reverse_proxy localhost:3000 }`.

## Configuration in `.env`

| Variable | Purpose |
| --- | --- |
| `PUBLIC_URL` | Public address, used in emails and the API description |
| `PORT` | Port the app listens on (default 3000) |
| `TZ` | Time zone for the registration deadline and timestamps |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Database name, user and password (Docker Compose builds the connection from these) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | Outgoing email. **Leave `SMTP_HOST` empty to disable email**: messages are then only written to the log |
| `EMAIL_SENDER_NAME`, `EMAIL_FROM`, `REPLY_TO_EMAIL` | Sender name, sender address and reply-to address of the emails |
| `SMS_GATEWAY_URL`, `SMS_API_TOKEN`, `SMS_SENDER_ID` | Optional SMS confirmation (see below) |
| `API_RATE_PER_MINUTE` | Requests per minute per API key (default 300) |
| `API_WEBHOOK_ALLOW_PRIVATE` | `1` allows webhook receivers on private networks and `http://` (private installations only) |

Everything about the event itself (name, dates, prices, rooms, languages, branding, registration open/closed, announcements) is edited in the browser and stored in the database. `src/config.js` only holds the defaults for the first start.

### SMS (optional)

Set `SMS_GATEWAY_URL`, `SMS_API_TOKEN` and `SMS_SENDER_ID` to send a short confirmation SMS with the booking reference to guests who entered a phone number. The sender ID is the alphanumeric name shown to the recipient: at most 11 letters or digits, approved by your SMS provider. The request format is that of the Setera HTTP gateway; other gateways need a small change in `src/sms.js`. Numbers need a country prefix. `SMS_MAX_PER_INSTANCE` caps the number of messages. Check that your terms and privacy notice mention SMS before enabling it.

## Backups

Everything is in the PostgreSQL database. Back it up with a normal `pg_dump` of the database, or copy the Docker volume while the stack is stopped. Remember that **a backup contains personal data**: delete backups on the same schedule as the bookings (see [Data Protection](Data-Protection)). Never commit dumps or CSV exports to Git; `.gitignore` excludes `.xlsx`, `.csv` and `.env`.

The tables and columns are described in [`docs/DATABASE.md`](https://github.com/OH2LAK/event-booking-system/blob/main/docs/DATABASE.md) in the repository.

## Running without Docker

You need Node.js 20 or newer and a PostgreSQL database.

```bash
npm install
DATABASE_URL=postgres://user:pass@localhost:5432/vushf SETUP_PASSWORD=a-real-secret SESSION_SECRET=x node src/server.js
```

The schema is applied automatically on start.

## Upgrading

```bash
git pull
docker compose up --build -d
```

New tables and columns are added automatically at start. If you have changed the code yourself, read the commit messages before pulling.
