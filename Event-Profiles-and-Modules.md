# Event Profiles and Modules

What the booking page offers is decided by four **module switches** in the *Event profile and modules* group of the **Event setup** card. A **profile** is only a starting point that sets the switches; you can change any switch afterwards, so mixed events work.

## The switches

| Switch | What it turns on |
| --- | --- |
| Rooms and single beds | Hotel rooms, joining a room with its booking reference, organizer-assigned single beds |
| Camping | Camper van and tent spots |
| Day attendance | Registration as a visitor for the event days, with optional extras such as meals |
| Vendor spaces | Flea market tables, trunk sales, booths and similar spaces (see [Vendor Spaces](Vendor-Spaces)) |

At least one switch must stay on.

## The profiles

| Profile | Rooms | Camping | Day attendance | Vendor spaces |
| --- | --- | --- | --- | --- |
| Overnight event | on | on | on | off |
| One-day event | off | off | on | off |
| Hamfest / fair | off | off | on | on |
| Custom | whatever you set | | | |

Choosing a profile sets the four switches. Changing a switch by hand moves the profile to the matching preset, or to *Custom* when none matches. Examples of hybrids: a hamfest with camping, a weekend meeting with a flea market, a one-day event with a few hotel rooms.

## What changes for guests

* The landing page shows only the cards that make sense: accommodation and "join a room" when rooms or camping is on, the day-attendance card when that is on, and a **Vendor registration** card when vendor spaces are on and at least one space exists.
* When neither rooms nor camping is on, the event has no accommodation: the availability bar is hidden, all event days are included for attendees, and the meeting fee is the only base price (set it to 0 for a free event).
* Switching a module off hides it and refuses new bookings of that kind. Existing bookings stay as they are.
* The API follows the same rules: `GET /event` shows the `profile` and the `modules`, and `POST /bookings` only accepts the booking types of switched-on modules.

## Upgrading

An event saved before modules existed keeps working: *overnight* is read as rooms, camping and day attendance on; *one-day* as day attendance only. The older `EVENT_MODE` value is still kept and is derived from the modules (`overnight` when rooms or camping is on, otherwise `day`).
