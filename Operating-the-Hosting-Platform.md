# Operating the Hosting Platform

This page is for whoever **runs the hosting service** (for example `hamradio-events.com`) for other organizers. Organizers who only order a hosted event should read [Hosted Service](Hosted-Service).

The platform lives in the `platform/` folder of the repository; the server infrastructure is in `infra/`. The booking app itself stays single-event: each paid event gets its **own isolated instance** with its own container, its own database and role, and its own address `<name>.hamradio-events.com`. The platform only adds ordering, payment and automation around it.

> **Status.** The platform code is tested with a fake Docker runner, a fake Stripe and a fake Cloudflare. The real Docker runner, real Stripe, real Cloudflare for SaaS and the Terraform files have **not** been exercised against live services yet. Test with Stripe test keys and a spare domain first. The Terraform files were written without `terraform validate`/`plan`; run them and check provider versions before use.

## Flow

1. The organizer fills in the order form on the website (including event type and an optional own domain) → `POST /api/order` (honeypot, per-IP limit, name validation).
2. You get an email and review the order in the **operator page** (`/operator`): **Approve** (set the price) or **Reject**.
3. Approve creates a Stripe Checkout Session and emails the payment link (a price of 0 skips payment).
4. Stripe calls `/stripe/webhook` (signature verified, replays ignored) → the instance is provisioned: database and role, a one-shot `init-event` container that pre-fills the event, and the app container with Traefik labels and resource limits.
5. The organizer gets the address and a one-time first-time setup code by email, creates their own account (the email address of the order) and sets up two-factor authentication.
6. An hourly job warns before erasure, suspends the instance after the event, and erases the database and container `RETENTION_DAYS` (default 30) after the event end date.

The event type (`overnight` or `day`) from the order form is passed to the new instance as `EVENT_MODE`, and the API is created **switched off** (`API_ENABLED: 'no'`).

## Pieces

| Path | What |
| --- | --- |
| `platform/src/app.js` | Public order API, Stripe webhook, operator UI |
| `platform/src/provisioner.js`, `tenantDb.js`, `runners/` | Create, suspend, resume and erase instances (Docker CLI via `execFile`) |
| `platform/src/lifecycle.js` | Warning, suspension, erasure, domain polling |
| `platform/src/stripe.js` | Checkout Session over REST and webhook signature check |
| `platform/src/cloudflare.js`, `domains.js` | Own domains through Cloudflare for SaaS |
| `platform/deploy/` | docker-compose for Postgres, Traefik and cloudflared; systemd unit |
| `infra/` | Terraform: Hetzner VPS, firewall, Cloudflare Tunnel, DNS |
| `platform/tests/run.js` | Integration test (real Postgres, fake Docker, fake Stripe, fake Cloudflare) |

## Setting it up

1. `infra/` → `terraform apply` (see `infra/README.md`), or any VPS with Docker and Node 22.
2. Publish the app image: push to `main`; `.github/workflows/docker.yml` builds `ghcr.io/oh2lak/event-booking-system`. If the package is private, run `docker login ghcr.io` on the server.
3. On the server: edit `/opt/ebs/host.env`, then `docker compose -f deploy/docker-compose.yml --env-file /opt/ebs/host.env up -d`.
4. Create the platform database: `docker exec -it ebs-host-ebs-postgres-1 psql -U postgres -c "CREATE DATABASE platform"`.
5. Copy `.env.example` to `/etc/ebs-platform.env` (mode 600), fill it in, then `cd platform && npm ci --omit=dev` and `systemctl enable --now ebs-platform`.
6. Stripe: create a webhook endpoint `https://platform.hamradio-events.com/stripe/webhook` for `checkout.session.completed`; put the signing secret and your secret key in the env file. Test with Stripe test keys first.
7. Test end to end with `RUNNER=fake` and price 0, then with a real order.

The price is `EVENT_PRICE_CENTS` (default shown in the operator page; override it per order when approving). Set `STRIPE_AUTOMATIC_TAX=1` only after configuring Stripe Tax.

## Own domains (Cloudflare for SaaS)

An organizer can order their own subdomain, such as `ilmo.myclub.fi`, for an extra fee.

1. The order form has an optional domain field. The platform accepts a domain only when `CF_API_TOKEN` and `CF_ZONE_ID` are set, and only subdomains (three or more labels) outside `hamradio-events.com`. The order form on the website asks the organizer to tick that they own or administer the domain (checked in the form only, so verify it when you approve the order).
2. When you approve the order the domain fee (`CUSTOM_DOMAIN_FEE_CENTS`, or what you type in the operator page) is added to the hosting fee and shown as its own line in Stripe Checkout.
3. After payment the instance answers at `<slug>.hamradio-events.com` and at the own domain, and the instance's public URL is the own domain. The platform creates a **custom hostname** with the Cloudflare API and emails the organizer the DNS record to add: `CNAME <domain> → custom.hamradio-events.com` (plus an ownership TXT record if validation is slow).
4. Every 10 minutes the platform checks pending hostnames and emails the organizer when the hostname and certificate are active. The operator page shows the state (`pending`, `active`, `failed`) with buttons **Check domain** and **Retry domain**.
5. When the instance is erased the custom hostname is deleted too (it counts against the Cloudflare quota until deleted). If that call fails you get an email to remove it by hand.

One-time setup:

1. Cloudflare dashboard → the zone → SSL/TLS → **Custom Hostnames**: enable Cloudflare for SaaS. `infra/` creates the proxied `custom` DNS record and the fallback origin; without Terraform, create a proxied CNAME `custom` → `<tunnel-id>.cfargotunnel.com` and set it as the fallback origin.
2. The tunnel's last ingress rule must send unknown host names to Traefik (`http://localhost:8081`), not to a 404.
3. Create an API token: Zone → SSL and Certificates: Edit, restricted to the zone. Put it in `CF_API_TOKEN`, and the zone ID in `CF_ZONE_ID`.
4. Test with your own spare domain before selling it.

Cloudflare lists 100 custom hostnames as included on the Free, Pro and Business plans and a small monthly fee per extra hostname; check the current terms. Subdomains only; the customer needs a DNS provider that lets them add a CNAME (on Cloudflare DNS the record should be "DNS only"). **Not verified against live Cloudflare:** do the first real hostname by hand to confirm that the validation method (`http`) and the tunnel route work together.

## Security notes

* The control plane runs on the host, not in a container, so the Docker socket is never exposed to it. Whoever controls it controls Docker: keep the operator password long and consider protecting `platform.` with Cloudflare Access.
* Tenant containers run with `--cap-drop ALL`, `no-new-privileges`, a read-only root filesystem, memory/CPU/PID limits, and a database role that can only reach its own database (10 connections).
* Traefik reads the Docker socket read-only; only the tunnel can reach it (bound to localhost).
* The first-time setup code is random per instance and shown only in the email to the organizer; it only creates the first account.

## Data protection (checklist, not legal advice)

Hosting other organizers' attendee data makes you a **processor** (they are the controllers). You will need a data processing agreement, terms of service (what is promised and what happens at expiry), a privacy notice for the order form, a backup and retention policy (the platform erases data automatically 30 days after the event by default), and correct VAT handling on the fee. Have these reviewed by someone qualified.

## Not built yet

SumUp payments, guest payments to the organizer's own Stripe account (Connect), automatic backups of tenant databases, and upgrading running instances to a new image (for now: recreate the container; the data persists).
