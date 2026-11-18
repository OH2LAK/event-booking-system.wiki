# Event Structure and Rooms

All of this is edited on the setup page (`/?setup=1`).

## Event structure

The **Event structure** card defines the shape of your event:

* **Event days**: the core period, 1 to 7 days, each with a long and a short label. Day visitors choose among these days.
* **Nights included in the room price**: normally the number of days. Room, camper and single-bed prices cover this many nights.
* **Extra nights** (optional): nights before or after the core period, for example "Thursday night". Room and single-bed guests can add them. Each costs the room price divided by the nights included. Joiners always get the extra nights of the room they join.
* **Meal package**: switch on or off, set a one-line summary and the contents (one item per line). The price is set under Pricing.

Days and extra nights that already have bookings cannot be removed. Press **Save event structure**; the page reloads. Individually priced meals are not supported; use the meal package, or [extras](Pricing-Extras-and-Payments).

### Per-night mode

Set *How are rooms booked?* to *Per night* to let guests choose which nights they stay. Each event day then has exactly one night, and the room price is split evenly across the nights (a partial stay costs `room price x nights stayed / core nights`, rounded). Availability is counted per night, so a room type can be full on one night and still open on another.

* Applies to rooms and single beds only; camper and tent bookings stay whole-event.
* Roommates inherit the primary booker's nights and extra nights.
* Choosing every night is the same as the default whole-event stay.
* You cannot switch back to *Whole period* while any booking has specific nights, and you cannot remove a day or extra night that bookings use.

## One-day events

Choose *One-day event* as the **Event type** in Event setup. The booking page then has no rooms, camping or nights: everyone registers as an attendee, the event days are all included and the meeting fee is the only base price (set it to 0 for a free event). Define a single day in *Event structure*. Optional [extras](Pricing-Extras-and-Payments) such as a lunch still work, and so do payment status, languages, the API and everything else. Via the API a one-day event only accepts `type: "dayvisitor"`.

## Room types

The **Room types** card defines the accommodation you offer. Each row has:

| Field | Meaning |
| --- | --- |
| Id | Short code such as `2S`; fixed after saving |
| English description | Shown to guests and in emails |
| Finnish description | Optional, used in the report tool |
| Persons | Persons per room |
| Count | Number of rooms |
| Price | Price per room, in the native currency |

Use **+ Add room type**, the arrows to reorder and the cross to delete, then press **Save room types**.

Rules: a room type that already has bookings cannot be deleted (set its count to 0 instead) and its capacity cannot be changed. Single-person types drive the "single bed" rule and two-person types can allow solo use.

## Room inventory

Set how many rooms of each type exist, plus the number of camper van and tent spots, then press **Save inventory**. Lowering a number below what is already booked does not cancel anything; it only stops new bookings.

## Booking types

| Type | What it is |
| --- | --- |
| `room` | A room of a type you defined. The first guest is the *primary booker*; others join with the booking reference. Optionally one person can take a multi-person room alone (*Allow solo double room*). |
| `camper` | A camper van spot. Others can join a camper booking. |
| `tent` | A tent spot for the whole event. Can be switched off with *Tent spots enabled*. |
| `singlebed` | An organizer-assigned single bed. Only offered when all single rooms are full and a multi-person room has a free bed, and the slots under Pricing are above 0. |
| `dayvisitor` | A visitor who picks the days they attend. The type for one-day events. |

## How prices are built

Room price divided by the room's persons per guest (the whole price for a solo room), plus the meeting fee, plus the meal package if chosen, plus chosen extras. Each extra night costs the room price divided by the nights included in the room price, split the same way. Camper vans are charged per night, tents per event.
