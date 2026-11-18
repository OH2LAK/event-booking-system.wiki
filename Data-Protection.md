# Data Protection

The system collects personal data of event participants, so the organizer is the **data controller**. This page summarizes what the software does and what you still have to do. It is a practical guide, not legal advice: check it against your own situation and your country's rules. The full text is in [`docs/GDPR.md`](https://github.com/OH2LAK/event-booking-system/blob/main/docs/GDPR.md).

## What the software does

* **Privacy notice** generated from Event setup and served at `/privacy`; the booking form shows a short statement and requires the guest to confirm it. The time of the confirmation is stored.
* **Data minimization:** phone, dietary requirements, shirt size and free text are optional. The dietary field says that filling it in is consent for catering use only.
* **Public list is opt-in:** "Who's coming?" shows only callsign and first name, only for guests who ticked the box.
* **Retention:** Event setup holds the last day of the event and a retention period (default 30 days). The setup page shows a banner when the deadline is close or passed. A *retention hold* pauses the reminders while a dispute is open.
* **Access and portability:** *Export data (JSON)* in Edit booking.
* **Erasure:** *Erase data…* in Edit booking deletes the booking and the log entries that mention it, and optionally emails the person first.
* **Event shutdown:** erases all bookings and logs, closes registration, removes the deleted rows physically and verifies the result. It also revokes all API keys, switches webhooks off and empties the webhook queue.
* **Security:** login required for admin areas, signed HttpOnly cookies, login throttling, no published database port, `Cache-Control: no-store`, no third-party fonts or scripts, no cookies for guests.

## What you must still do

1. Fill in the privacy fields in Event setup: controller, contact email, last day of the event, retention days.
2. Read the generated notice at `/privacy` and make it true: who else receives data (hotel, caterer), where the server and email provider are.
3. Sign data processing agreements with hosting and email providers if needed.
4. Use HTTPS. Admin accounts need a password and a second factor; give the booking admin role to staff and the setup role to one or two people, and delete accounts when someone leaves.
5. Delete **backups, exported CSV files and print-outs** yourself; the app cannot reach them.
6. Keep a record of processing and be ready to report a breach within 72 hours if your country requires it.
7. Do not reuse the data for something else, such as marketing another event, without a new legal basis.

## Requests from participants

Verify that the request comes from the person (for example by replying to the email address on the booking) and answer within one month.

| Request | What to do |
| --- | --- |
| "Send me my data" | Edit booking → **Export data (JSON)**, send it to the booking's email address. |
| "Correct my data" | Edit the booking. |
| "Delete my data" | **Erase data…**. If the person is the primary booker of a shared room, move or erase the roommates first. |
| "Remove me from the public list" | Untick **Publish consent**. |

## Event shutdown

After the event, and when no dispute is open: setup page → *Data protection and event shutdown*. Download what you still need, choose whether to send a final notice to everyone, tick the extra box if the event has not ended, type `ERASE ALL DATA` and press the red button. A verification table shows that the data is gone. If a matter is open, enter a short reason under *Retention hold*; the shutdown is blocked until you clear it.

On [hosted events](Hosted-Service) the platform also erases the database and container automatically 30 days after the event end date.

## Integrations

Vendors can list names of other people who need an entry ticket. These are personal data of third parties supplied by the booker; they are kept only with the booking, included in its data export and erased with it. See [Vendor Spaces](Vendor-Spaces).

[Webhooks](Webhooks) with full booking data send personal data to addresses you enter; only use receivers you are allowed to give the data to. When a booking is erased, queued webhook messages about it are deleted and a `booking.erased` message with only the reference is sent, so other systems can delete their copy. API keys with `stats` see no personal data.
