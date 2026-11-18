# Event Booking System

An open-source booking system for events, built for radio amateur meetings and club events but usable for any event.
Guests book rooms, camper van or tent spots, or register as day visitors; organizers manage everything in the browser.
Node.js 22, Express and PostgreSQL, started with Docker Compose.

| Guest booking form | Booking admin | Event setup |
| --- | --- | --- |
| ![Booking form](https://raw.githubusercontent.com/OH2LAK/event-booking-system/main/docs/screenshots/guest/booking-form.png) | ![Bookings table](https://raw.githubusercontent.com/OH2LAK/event-booking-system/main/docs/screenshots/admin/bookings-table.png) | ![Pricing](https://raw.githubusercontent.com/OH2LAK/event-booking-system/main/docs/screenshots/setup/pricing.png) |

## Where do I start?

| I want to... | Read |
| --- | --- |
| Try it in five minutes | [Quick Start](Quick-Start) and the [live demo](https://demo.hamradio-events.com) |
| Have someone else run it for my event | [Hosted Service](Hosted-Service) |
| Run it myself | [Self-Hosting](Self-Hosting) |
| Set up my event after installing or ordering | [First Event Setup](First-Event-Setup) |
| Handle bookings, payments and check-in | [Managing Bookings](Managing-Bookings), [Pricing, Extras and Payments](Pricing-Extras-and-Payments), [Check-in and Reports](Check-in-and-Reports) |
| Connect another system (accounting, a web shop, a club register) | [API Overview](API-Overview), [API Reference](API-Reference), [API Examples](API-Examples), [Webhooks](Webhooks) |
| Give my team access securely (accounts, 2FA) | [Admin Accounts and 2FA](Admin-Accounts-and-2FA) |
| Understand the data protection side | [Data Protection](Data-Protection) |
| Run the hosting service for other organizers | [Operating the Hosting Platform](Operating-the-Hosting-Platform) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Contribute code or translations | [Development](Development) |

## What it can do

* **Booking types:** rooms (any sizes you define), camper van spots, tent spots, organizer-assigned single beds, and day visitors who pick their days. Guests can join an existing room with its booking reference.
* **Event profiles and modules:** overnight events, one-day events, hamfests and hybrids, built from switches for rooms, camping, day attendance and vendor spaces ([Event Profiles and Modules](Event-Profiles-and-Modules)).
* **Vendor spaces** for flea markets and fairs: tables, trunk sales and booths with price, day, times and details, vendor-only registration and entry-ticket names ([Vendor Spaces](Vendor-Spaces)).
* **Optional extras** (dinner, excursion, workshop) that have their own price, capacity and deadline.
* **Prices and payments:** prices per room type, meal package, meeting fee; one native currency with optional approximate display currencies; payment status per booking (unpaid, paid, waived).
* **20 languages** for the booking pages and emails; texts are plain JSON files and event texts can be translated in the browser.
* **Two roles:** the booking admin for the whole registration team and a separate setup role for the one or two people who configure the event.
* **Report and check-in tool** for use at the venue.
* **API and webhooks** for connecting other systems, with scoped API keys, CSV/JSON exports and signed webhook messages.
* **Data protection tools:** generated privacy notice, per-person export and erasure, retention reminders and an event shutdown that erases all personal data.

## Links

* Website: <https://hamradio-events.com>
* Demo (resets itself every night): <https://demo.hamradio-events.com>
* Source code and issues: <https://github.com/OH2LAK/event-booking-system>
* Project by Finskas Networks Oy and OH2LAK.
