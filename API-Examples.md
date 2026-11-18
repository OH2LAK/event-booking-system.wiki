# API Examples

Examples for the most common integrations. They use the conventions of the [API Overview](API-Overview) and the fields of the [API Reference](API-Reference). Replace the address and key with your own. Keep keys in environment variables or a secrets store, never in code you share.

```bash
export BASE=https://your-event.example.com/api/v1
export KEY=ebk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## curl and jq

**Show free places on your club's web page** (a key with only `stats`; run it on your server, not in the browser):

```bash
curl -s -H "Authorization: Bearer $KEY" $BASE/availability | jq '.rooms[] | {name, free, price}'
```

**How many are coming, and how much is unpaid:**

```bash
curl -s -H "Authorization: Bearer $KEY" $BASE/stats | jq '{active: .bookings.active, unpaid: .payments.outstandingTotal, byType: .bookings.byType}'
```

**A list of everyone who has not paid yet, as CSV** (for accounting, from a cron job):

```bash
curl -s -H "Authorization: Bearer $KEY" "$BASE/export/bookings.csv?paymentStatus=UNPAID&activeOnly=true" -o unpaid.csv
```

**Names and emails of unpaid guests:**

```bash
curl -s -H "Authorization: Bearer $KEY" "$BASE/bookings?paymentStatus=UNPAID&activeOnly=true&limit=200" \
  | jq -r '.data[] | [.ref, .name, .email, .totalPrice] | @tsv'
```

**Mark one booking paid:**

```bash
curl -s -X PATCH $BASE/bookings/OH2ABC-7 -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"paymentStatus":"PAID"}' | jq '{ref, paymentStatus, paidAt}'
```

**Cancel a booking and tell the guest:**

```bash
curl -s -X DELETE "$BASE/bookings/OH2ABC-7?sendEmail=true" -H "Authorization: Bearer $KEY" | jq '{ref, status}'
```

**Is the API reachable and the key valid?** (good for monitoring)

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $KEY" $BASE/ping   # 200 = fine
```

## Python

A small client with paging, creating bookings safely and retries. Needs `pip install requests`.

```python
import os
import time
import requests

BASE = os.environ["EBS_BASE"]          # https://your-event.example.com/api/v1
KEY = os.environ["EBS_KEY"]

session = requests.Session()
session.headers["Authorization"] = f"Bearer {KEY}"


def all_bookings(**filters):
    """Yield every booking that matches the filters, following the paging."""
    after = None
    while True:
        params = dict(filters, limit=200)
        if after:
            params["after"] = after
        r = session.get(f"{BASE}/bookings", params=params, timeout=30)
        r.raise_for_status()
        page = r.json()
        yield from page["data"]
        after = page["nextAfter"]
        if not after:
            break


def create_booking(payload, order_id):
    """Create a booking. Safe to call again after a timeout: the Idempotency-Key prevents duplicates."""
    headers = {"Idempotency-Key": f"shop-{order_id}"}
    for attempt in range(6):
        try:
            r = session.post(f"{BASE}/bookings", json=payload, headers=headers, timeout=30)
        except requests.RequestException:
            time.sleep(2 ** attempt)
            continue
        if r.status_code in (200, 201):
            return r.json()
        error = r.json().get("error", {})
        retryable = r.status_code in (429, 502, 503, 504) or error.get("code") == "request_in_progress"
        if retryable:
            time.sleep(2 ** attempt)
            continue
        raise RuntimeError(f"Booking refused ({r.status_code}): {error.get('code')}: {error.get('message')}")
    raise RuntimeError("Gave up after several attempts")


def mark_paid(ref):
    r = session.patch(f"{BASE}/bookings/{ref}", json={"paymentStatus": "PAID"}, timeout=30)
    r.raise_for_status()
    return r.json()


if __name__ == "__main__":
    unpaid = list(all_bookings(paymentStatus="UNPAID", activeOnly="true"))
    print(f"{len(unpaid)} unpaid bookings, {sum(b['totalPrice'] for b in unpaid)} {unpaid[0]['currency'] if unpaid else ''}")

    booking = create_booking({
        "callsign": "OH2ABC", "name": "Matti Meikäläinen", "email": "matti@example.com", "country": "FI",
        "type": "tent", "extras": [{"id": "dinner", "qty": 1}],
        "language": "en", "publishConsent": False, "privacyAck": True,
    }, order_id="1001")
    print(booking["ref"], booking["totalPrice"], booking["paymentStatus"])
```

A `409` such as `exists` or `addonFull` and a `422` are final answers: show the message to the user instead of retrying. Only the cases in `retryable` are worth retrying.

## Node.js

Needs Node.js 18 or newer (`fetch` is built in). The example uses top-level `await`, so save it as `example.mjs`.

```js
const BASE = process.env.EBS_BASE;   // https://your-event.example.com/api/v1
const KEY = process.env.EBS_KEY;

async function api(method, path, body, headers = {}) {
  const res = await fetch(BASE + path, {
    method,
    headers: { Authorization: `Bearer ${KEY}`, ...(body ? { 'Content-Type': 'application/json' } : {}), ...headers },
    body: body ? JSON.stringify(body) : undefined,
  });
  const json = await res.json().catch(() => null);
  if (!res.ok) throw Object.assign(new Error(json?.error?.message || res.statusText), { status: res.status, code: json?.error?.code });
  return json;
}

// free rooms
const av = await api('GET', '/availability');
console.log(av.rooms.map(r => `${r.name}: ${r.free} free`).join('\n'));

// create a booking from a web shop order
const booking = await api('POST', '/bookings', {
  callsign: 'OH2ABC', name: 'Matti Meikäläinen', email: 'matti@example.com', country: 'FI',
  type: 'room', roomId: '2S-W', fullBoard: true, privacyAck: true, language: 'fi',
}, { 'Idempotency-Key': 'shop-order-1001' });
console.log(booking.ref, booking.totalPrice);

// mark it paid when the payment arrives
await api('PATCH', `/bookings/${booking.ref}`, { paymentStatus: 'PAID' });
```

## Google Sheets (Apps Script)

Copies all active bookings into a sheet. In the spreadsheet: *Extensions → Apps Script*, paste the code, add the script properties `BASE` and `KEY` under *Project Settings*, and run `importBookings` (or add a time-driven trigger).

```javascript
function importBookings() {
  const props = PropertiesService.getScriptProperties();
  const res = UrlFetchApp.fetch(props.getProperty('BASE') + '/export/bookings.csv?activeOnly=true', {
    headers: { Authorization: 'Bearer ' + props.getProperty('KEY') },
    muteHttpExceptions: true,
  });
  if (res.getResponseCode() !== 200) throw new Error(res.getResponseCode() + ' ' + res.getContentText());
  const rows = Utilities.parseCsv(res.getContentText().replace(/^﻿/, ''));
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sheet = ss.getSheetByName('Bookings') || ss.insertSheet('Bookings');
  sheet.clearContents();
  sheet.getRange(1, 1, rows.length, rows[0].length).setValues(rows);
}
```

Remember that the sheet then holds personal data: share it only with people who need it, and delete it when the event is over ([Data Protection](Data-Protection)). For counts only, use a `stats` key and the `/stats` or `/export/extras.csv` endpoint instead.

## Webhook receivers

Both examples verify the signature against the raw body and reject old messages. The secret is the `whsec_…` value shown when you created the webhook. See [Webhooks](Webhooks) for the format.

### Node.js (Express)

```js
const crypto = require('crypto');
const express = require('express');

const SECRET = process.env.EBS_WEBHOOK_SECRET;
const seen = new Set();   // use a database or cache in real life: ids repeat when deliveries are retried

function valid(rawBody, header, secret) {
  const m = /^t=(\d+),v1=([0-9a-f]{64})$/.exec(header || '');
  if (!m || Math.abs(Date.now() / 1000 - Number(m[1])) > 300) return false;
  const expected = crypto.createHmac('sha256', secret).update(m[1] + '.' + rawBody).digest('hex');
  return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(m[2]));
}

const app = express();
// the raw body is needed: do not use express.json() on this route
app.post('/ebs-webhook', express.raw({ type: 'application/json', limit: '1mb' }), (req, res) => {
  const raw = req.body.toString('utf8');
  if (!valid(raw, req.get('X-Webhook-Signature'), SECRET)) return res.status(401).end();
  const msg = JSON.parse(raw);
  res.status(200).end();                       // answer first, then work
  if (seen.has(msg.id)) return;
  seen.add(msg.id);

  switch (msg.type) {
    case 'booking.created':   console.log('new booking', msg.data.booking.ref, msg.data.booking.callsign); break;
    case 'booking.paid':      console.log('paid', msg.data.booking.ref); break;
    case 'booking.updated':   console.log('changed', msg.data.booking.ref, msg.data.changed); break;
    case 'booking.cancelled': console.log('cancelled', msg.data.booking.ref); break;
    case 'booking.erased':    console.log('delete everything you hold about', msg.data.ref); break;
  }
});
app.listen(8080);
```

### Python (Flask)

```python
import hashlib
import hmac
import os
import re
import time

from flask import Flask, request

SECRET = os.environ["EBS_WEBHOOK_SECRET"].encode()
app = Flask(__name__)
seen = set()   # use a database or cache in real life


def valid(raw_body: bytes, header: str) -> bool:
    m = re.fullmatch(r"t=(\d+),v1=([0-9a-f]{64})", header or "")
    if not m or abs(time.time() - int(m[1])) > 300:
        return False
    expected = hmac.new(SECRET, m[1].encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, m[2])


@app.post("/ebs-webhook")
def hook():
    raw = request.get_data()                      # the raw bytes, exactly as received
    if not valid(raw, request.headers.get("X-Webhook-Signature", "")):
        return "", 401
    msg = request.get_json(force=True)
    if msg["id"] in seen:                         # a retry of something already handled
        return "", 200
    seen.add(msg["id"])
    if msg["type"] == "booking.created":
        print("new booking", msg["data"]["booking"]["ref"])
    elif msg["type"] == "booking.erased":
        print("delete everything about", msg["data"]["ref"])
    return "", 200
```

## Typical integrations

**Web shop or member portal that sells event places.** Show availability from `GET /availability` (a `stats` key, called from your server). When someone orders, `POST /bookings` with `Idempotency-Key` = your order number and `paymentStatus: "PAID"` if you collected the money, or leave it `UNPAID` and mark it paid later. Show the error `message` to the buyer when the booking is refused. If your shop sends its own confirmation, set `sendNotifications: false`.

**Accounting.** A nightly job pulls `GET /export/bookings.csv?activeOnly=true` or pages through `/bookings?createdSince=...`, creates invoices and, when a payment is booked, calls `PATCH /bookings/{ref}` with `{"paymentStatus":"PAID"}`. Subscribe to `booking.cancelled` to void invoices.

**Club register or mailing list.** Subscribe to `booking.created` and `booking.updated` webhooks, upsert by `ref`, and on `booking.erased` delete the person. Use a periodic `GET /bookings` to catch up if your receiver was down for longer than the retry window (about nine hours).

**Dashboard.** Poll `GET /stats` every few minutes with a `stats` key. Draw booked versus capacity per room type from `accommodation.rooms`, outstanding payments from `payments.outstandingTotal`, and extras from `extras`.

**Catering list.** `GET /export/extras.csv` gives the total quantity per extra to order; `GET /bookings?...` with `dietary` gives the dietary requirements per guest (personal data: use a `bookings:read` key and treat the result carefully).
