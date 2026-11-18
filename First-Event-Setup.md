# First Event Setup

Everything that identifies your event is edited in the browser on the **setup page**: `<your site>/?setup=1`, where you create your account with the first-time setup code (`SETUP_PASSWORD`; hosted events: the code from the welcome email) and set up two-factor authentication. See [Admin Accounts and 2FA](Admin-Accounts-and-2FA). Sessions last 12 hours.

On a fresh install the **Event setup** card at the top opens by itself. Until you save it, visitors only see a "booking is not open yet" page.

## Checklist

1. **Event setup card.** Fill in event name (full and short), organizer, venue, dates text, check-in and check-out texts, contact email, sender name, logos and accent color. Required: event name, short name and organizer. Logo and home URLs must start with `https://`; the accent color is a hex value. Press **Save event setup**. Changes apply immediately.
2. **Event profile and modules.** Pick a profile (*Overnight event*, *One-day event*, *Hamfest / fair* or *Custom*) and adjust the switches for rooms, camping, day attendance and vendor spaces. See [Event Profiles and Modules](Event-Profiles-and-Modules) and, for flea markets, [Vendor Spaces](Vendor-Spaces).
3. **Privacy and data retention** group: data controller (defaults to the organizer), privacy contact email, the **last day of the event**, retention days (default 30). These feed the privacy notice at `/privacy`. See [Data Protection](Data-Protection).
4. **Currency and languages.** Choose the native currency (default EUR) and the enabled languages. See [Pricing, Extras and Payments](Pricing-Extras-and-Payments) and [Languages](Languages).
5. **Event structure** card: the days of the event, optional extra nights, the meal package.
6. **Room types** and **Room inventory** (overnight events): which rooms you have, how many and their prices.
7. **Pricing**: meal package, camper van, tent, single bed, meeting fee.
8. **Extras** (optional): dinner, excursion, workshop, each with price and capacity.
9. **How guests pay**: a short text shown on the booking page and in the confirmation email, for example "Pay at the door by card or cash".
10. **Translations**: translate your own texts (announcement, day labels, package texts, room names) for each enabled language.
11. **Open registration** in the booking admin (`/?admin=1`): switch *Registration open* on and, if you like, set *Registration closes*.
12. **Test it.** Make a test booking with a callsign like `TEST1`, check the confirmation email and the price, then cancel it in the booking admin.

## The two roles

| Role | Address | Can |
| --- | --- | --- |
| Setup | `/?setup=1` | Everything: event details, prices, room types, translations, API keys, event shutdown. Also opens the booking admin. |
| Admin | `/?admin=1` | Day-to-day work: registration settings, the bookings table, edits, report and check-in. **Cannot** change the event setup, so it is safe to give to the whole team. |

Both areas need an account with a second factor; invite your team from the **Admin users** card on the setup page.

## What guests see

* `/` is the booking form. `/?lang=fi` selects a language. `/privacy` is the generated privacy notice.
* `/?public=1` is the optional "Who's coming?" list that shows callsign and first name, only for guests who agreed.
* `/?join=<booking reference>` lets a roommate join an existing booking, even when registration is closed.
* `/?bypass=<token>` is a secret link that lets late registrants book even when registration is closed (see [Managing Bookings](Managing-Bookings)).
