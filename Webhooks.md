# Webhooks

A webhook is a message the booking system sends to an address of yours when something happens, so your system does not have to keep asking. The messages are signed, queued in the database and retried, so a short outage at your end loses nothing.

Create webhooks on the setup page (`/?setup=1`), **API and webhooks** card → *Add a webhook*. You do **not** need to switch on the API for webhooks, but you must be logged in with the setup password. Choose:

* **Name**: for your own reference.
* **Address**: where the messages are sent. Must start with `https://`.
* **Events**: which events to receive (all by default).
* **Data**: *full booking data*, or *no personal data* (only reference, type, status, payment status and price).

The **signing secret** (`whsec_…`) is shown **once** when the webhook is created. Copy it into your receiver. Buttons on each webhook: *Send test* (sends a test event now and shows what your receiver answered), *Turn off / on*, *New secret* (replaces the secret), *Log* (recent deliveries with status and errors) and *Delete*.

## Events

| Event | When |
| --- | --- |
| `booking.created` | A booking was made (booking form or API) |
| `booking.updated` | Something was changed (booking admin or API). A change that only marks the booking paid or cancelled sends `booking.paid` or `booking.cancelled` instead. |
| `booking.cancelled` | The status became `CANCELLED` |
| `booking.paid` | The payment status became `PAID` |
| `booking.erased` | A booking's personal data was erased. Contains only the reference: **delete your copy.** |
| `webhook.test` | Sent by the *Send test* button |

Changes made in the booking admin trigger webhooks too, not only changes made through the API.

## The message

An HTTP `POST` with a JSON body:

```json
{
  "id": "0b6a9e2e-6d3f-4c0e-9d36-3b9a3a1f0a55",
  "type": "booking.paid",
  "createdAt": "2027-03-02T10:00:03.120Z",
  "event": { "name": "Example Meet", "url": "https://your-event.example.com" },
  "data": {
    "booking": { "ref": "OH2ABC-7", "…": "same fields as GET /bookings/{ref}" },
    "changed": ["paymentStatus"]
  }
}
```

* `id` is unique per delivery and identical in the `X-Webhook-Id` header. Use it to ignore repeats.
* `data.changed` lists the changed fields (`paymentStatus`, `orgComment`, `extras` ...). It is not present for `booking.created`.
* With *no personal data*, `data.booking` contains only `ref`, `type`, `status`, `paymentStatus`, `totalPrice` and `currency`. Fetch details through the [API](API-Reference) if your key allows it.
* For `booking.erased`, `data` is `{ "ref": "OH2ABC-7" }`.
* For `webhook.test`, `data` is `{ "message": "..." }`.

Headers:

```
Content-Type: application/json
User-Agent: event-booking-system-webhook/1
X-Webhook-Id: <delivery id>
X-Webhook-Event: booking.paid
X-Webhook-Timestamp: 1772445603
X-Webhook-Signature: t=1772445603,v1=<hex>
```

## Verify the signature

`v1` is `HMAC-SHA256(secret, "<timestamp>.<raw request body>")` as lowercase hex, where the timestamp is the value in the header. Always check:

1. the signature, against the **raw body bytes** exactly as received (not re-serialized JSON),
2. in **constant time**,
3. and that the timestamp is recent (a few minutes), so old messages cannot be replayed.

Complete receivers in Node.js (Express) and Python (Flask) are on [API Examples](API-Examples#webhook-receivers).

## Delivery and retries

* Answer with any `2xx` status **within 8 seconds**. Do the real work afterwards (queue it) and answer quickly.
* Any other status, an error or a timeout counts as failed. The message is retried after **1 minute, 5 minutes, 30 minutes, 2 hours and 6 hours**, then given up (about nine hours in total).
* Redirects are not followed.
* A message can arrive **more than once** and in a **different order** than the events happened. Use the `id` to skip repeats, and fetch `GET /bookings/{ref}` when you need the current state instead of trusting the order.
* The card shows the result of the last delivery per webhook, the number of failures in a row and the number of messages waiting. *Log* lists the recent deliveries with their status and error.

## Rules for addresses

For safety, webhook addresses must start with `https://` and must not point to private or internal networks (localhost, `10.x`, `192.168.x`, `172.16-31.x`, link-local addresses and so on). The check is done again whenever a message is sent, and the connection goes to exactly the address that was checked. This stops a webhook being used to reach other services.

If you run the system yourself and really need a receiver on your own network, set `API_WEBHOOK_ALLOW_PRIVATE=1` in `.env`; that also allows `http://`. Do not do this on a shared or hosted installation.

For testing from your own computer, expose a local receiver with a tunnel (Cloudflare Tunnel, ngrok and similar) that gives you an `https://` address.

## Privacy

Queued messages hold the booking data until they have been delivered; the stored copy is removed after a successful delivery (and after 7 days for messages that keep failing). Erasing a booking deletes queued messages about it and sends `booking.erased`. Event shutdown deletes the whole queue and switches all webhooks off. If you do not need personal data in the receiver, choose *no personal data* and ask the API for details only when needed. See [Data Protection](Data-Protection).
