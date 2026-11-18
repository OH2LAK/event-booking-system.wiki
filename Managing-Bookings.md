# Managing Bookings

Day-to-day work happens in the **booking admin**: `<your site>/?admin=1`, sign in with your admin account and its second factor ([Admin Accounts and 2FA](Admin-Accounts-and-2FA)). The panel does not refresh itself; use **Refresh** to see bookings made by others.

## Dashboard

Cards computed from the bookings table: total bookings, booked and total rooms per room type (with which rooms are full and which are still open, e.g. `OH2ABC-7 (2/3)`), single beds, camper vans, tent spots, day visitors, meal packages, extra nights, totals per extra, and estimated revenue (the sum of stored prices). The cards count every row, including `CANCELLED` bookings.

## Registration settings

Change the values and press **Save settings**; they take effect immediately.

| Setting | What it does |
| --- | --- |
| Registration open | Switch registration on or off. |
| Registration closes | Date `YYYY-MM-DD`. Registration closes automatically at 23:59 on that date (server time zone, `TZ`). To reopen after the date has passed, move or clear the date. |
| Allow solo double room | Lets one person book a whole double room alone. They pay the full room price and nobody can join. |
| Allow single bed booking | Enables the single-bed option (see [Event Structure and Rooms](Event-Structure-and-Rooms)). |
| Announcement banner | Highlighted message on the booking page. Empty = hidden. |
| Registration closed message | Shown on the booking page when registration is closed. |
| Bypass link | A secret link, `<site>/?bypass=<token>`, that lets anyone with it register even when registration is closed. **Regenerate** creates a new token and invalidates old links, **Clear** disables it. Press **Save settings** after changing it. |
| Camper van info / Tent info | Shown when the guest picks that option and included in their confirmation email. |
| Price disclaimer | Shown under prices and in emails. Empty = hidden. |
| Tent spots enabled | Hide or disable tent bookings. |

Join links (`<site>/?join=<booking ref>`) always work, also when registration is closed, so roommates can still join an existing booking.

## The bookings table

Rooms are shown as groups: the primary booker with the joiners beneath. Camper vans are grouped the same way. Column headers sort the table; **Clear sort** returns to the grouped view. **Export CSV** downloads all rows with all fields. The **Extras** column shows what each booking chose; the **Payment** column shows `UNPAID`, `PAID` or `WAIVED` and can be toggled with a click.

Be careful with the CSV: it contains names, emails and phone numbers. Keep it off shared drives and out of Git. Spreadsheets can run formulas that start with `=`; the exports neutralize them, but if in doubt open the file in a text editor first.

### Edit booking

Opens a form for one booking. Editable: callsign, name, email, phone, country, status (`CONFIRMED`, `CANCELLED`, `NEEDS_ATTENTION`), day-visitor days, dietary requirements, meal package, extra nights, solo room, publish consent, staff flag, room number, additional information, organizer comment, chosen extras and payment status.

* **Send change notification email to guest** (ticked by default) emails the guest the updated services and total.
* Changing the meal package, extra nights, day-visitor days, solo room, extras or the booking type/room **recalculates that booking's price**.
* **Room number** is copied to everyone in the same room. It is for organizers only.
* **Organizer comment** is internal.
* **Staff** shows an organizer badge on the public "Who's coming?" page. **Publish consent** controls whether the guest appears there at all (callsign and first name only).
* Setting the status to **CANCELLED** on a room's primary booker flags every other active person in the room as `NEEDS_ATTENTION`, writes a note in their organizer comment and emails them asking them to contact the organizers. Reassign them (Change role) or cancel them too.
* A callsign can only have one active booking.
* **Export data (JSON)** and **Erase data…** handle requests from one person ([Data Protection](Data-Protection)).

**Change role** (room and single-bed bookings): *joiner → primary booker* picks a free room type and recalculates the price; *primary booker → joiner* moves the person into another room with a free bed and flags anyone who was in the old room as `NEEDS_ATTENTION`.

### Change accommodation

Moves a guest to another type: hotel room (choose the room type), camper van, tent, single bed or day visitor. The dialog shows the current and new accommodation with capacity and the price difference. It refuses when no room of the chosen type is left, or when the room's current joiners would not fit. Tick **Send change notification email to guest** to email the old and new accommodation, the price difference and the new breakdown.

## Typical tasks

| Task | How |
| --- | --- |
| Open or close registration | Registration settings: toggle and/or set the closing date, Save settings. |
| Let a late guest register | Give them the bypass link (Regenerate first if the old one was shared widely). |
| Raise a price | Pricing (setup): change and save, then Recalculate prices. |
| Add rooms | Room inventory (setup): raise the number, Save inventory. |
| Guest cancels | Edit booking: status `CANCELLED`. If it was a room's primary booker, deal with the flagged roommates. |
| Guest wants another room or a camper van | Change accommodation. |
| Assign hotel room numbers | Edit booking on any occupant: enter the room number; the whole room gets it. |
| Mark a booking paid | Click the payment badge, or Edit booking. |
| Mark organizers | Edit booking: tick **Staff**. |
| Remove someone from the public list | Edit booking: untick **Publish consent**. |

## Emails

The guest gets a confirmation, and the organizer a notification, for every booking. The primary booker of a room also gets an email when someone joins the room and when it is full. Guests get emails when their accommodation changes, when their booking is updated (if you leave the notification box ticked), and when their data is erased (if you choose to send the notice). Emails are sent in the language the guest used. Without SMTP configured the emails are only written to the log; failures are recorded in the event log as `email_failed` and the booking is saved either way.
