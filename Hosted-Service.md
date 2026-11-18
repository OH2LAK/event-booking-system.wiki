# Hosted Service

Organizing an event and just need the booking system? Finskas Networks Oy and OH2LAK host it for you at `your-event.hamradio-events.com`. You get your own instance: your own database, your own passwords, set up with the event name and organizer already filled in. It is the same software as the open-source version.

## How to order

1. Open the order form at <https://hamradio-events.com> (section "We host it for you").
2. Fill in the address you want (`my-event` gives `my-event.hamradio-events.com`), event name, short name, organizer, your name and email, the event end date and the **event type** (overnight event, one-day event, or hamfest / fair with vendor spaces; you can change the switches later, see [Event Profiles and Modules](Event-Profiles-and-Modules)). An own domain is optional, see below.
3. We review the request and reply with the price. Hosting is priced per event, quoted when the request is approved.
4. You get a payment link (Stripe Checkout). After payment the instance is created automatically. (If the price is 0 the payment step is skipped.)
5. You receive an email with the address of your event and a one-time **first-time setup code**.
6. Open `https://<your-event>.hamradio-events.com/?setup=1`, enter the code and create your account with the email address of your order. You then set up two-factor authentication (required) and invite your team; see [Admin Accounts and 2FA](Admin-Accounts-and-2FA). Continue with [First Event Setup](First-Event-Setup).

## What you get

* Your own isolated container and database. No other event can see your data.
* HTTPS and the server handled for you. (Automatic backups of individual event databases are not built yet, so export what you need from the booking admin.)
* Optional SMS confirmations to guests who give a phone number, sent with the sender name `HamEvents`.
* The full API ([API Overview](API-Overview)). It is **off** when the event is created. Switch it on in Event setup (group *Integrations*) if you need it.

## Your data and the lifecycle

You are the data controller for the attendees' personal data and we are the processor. Data is erased automatically **30 days after the event end date** you gave when ordering (this period is `RETENTION_DAYS`). Before that:

* you get warning emails before the erasure,
* after the event the instance is suspended, and
* then the database and container are erased.

Export anything you still need (for example the CSV from the report tool) before the erasure, and use the **Event shutdown** tool in setup if you want to erase earlier ([Data Protection](Data-Protection)). Read the terms and the privacy notice on the website before ordering.

## Own domain (optional, extra fee)

You can use your own address such as `ilmo.yourclub.fi`.

* **It only works if you own or administer the domain** and can add DNS records to it. If someone else controls the DNS (for example your IT department or a host), ask them to add the record.
* Use a **subdomain**, not the bare domain (a CNAME record cannot be set on a bare domain).
* You add one DNS record, a `CNAME` pointing to `custom.hamradio-events.com`, which we tell you after payment. We handle the certificate automatically. In some cases we also ask for an ownership TXT record.
* We send you an email when the address is active. Until then the instance already works at `<name>.hamradio-events.com`.
* If your DNS is on Cloudflare, set the record to "DNS only".
* The extra fee is quoted together with the price of the event. Join links in emails use your own domain once it is active.

## Questions

Use the contact address on the website, or open an issue in the repository for problems with the software itself.
