# Vendor Spaces

For hamfests and fairs you can offer **vendor spaces**: flea market tables, trunk sale spots, sales or demo booths, or anything you define yourself. Switch on *Vendor spaces* in [Event Profiles and Modules](Event-Profiles-and-Modules) (the *Hamfest / fair* profile does it for you), then define the spaces in the **Vendor spaces** card of the setup page.

## Defining a space

| Field | Meaning |
| --- | --- |
| Id | Letters, digits and `-`, up to 12 characters; fixed once saved; must differ from your extras |
| Name, description | Shown to guests; translatable in the Translations card |
| Type | Table, trunk sale, booth or other |
| Day, start and end time | One event day or all days; times are optional |
| Size, power, location | Free texts shown to the booker, for example "2 x 1 m", "230 V, 1 socket", "Hall B" |
| Price and pricing | *Per item* (price x quantity), *per metre* (the quantity is the number of metres) or *per day* (price x quantity x the number of event days, for spaces not tied to one day) |
| Unit label | For example "table" or "metre" |
| Max per booking, capacity | One booker's limit and the total number of units (0 = unlimited) |
| Sign-up closes | Last day the space can be chosen |
| Question to the booker | For example "What will you sell or show?"; can be required; translatable |
| On | Hide a space without deleting it |

## How guests use them

* **Vendor registration.** A separate card on the booking page for sellers who need no accommodation. The vendor chooses one or more spaces, answers the question for each, and gives **one contact person**. A callsign is optional: without one the booking gets a reference starting with `V`. There is no meeting fee, so the total is the spaces and any extras.
* **Added to a normal booking.** The same spaces appear as an optional section for day visitors, room and camper bookings, so a hybrid guest can book a table too.
* **Entry tickets for others.** The booker can list names, one per line, of other people who come along and need an entry ticket (at most 20 besides the contact person). Entry tickets are not priced by themselves: if you charge for them, add an extra such as "Entry ticket" in the Extras card.

## For the organizer

* The information the vendor supplies is what you work from. In **Edit booking** you can change the quantity, the answer to the question and the ticket names; the price keeps the snapshot taken at booking time until you use *Recalculate prices*.
* The bookings table shows vendor bookings with a *VENDOR* tag, and the Extras column lists the spaces with the booker's answers and the number of ticket names. The dashboard counts vendor bookings and totals per space.
* The report page (`/report`) has a **Myyjät ja myyntipaikat** (vendors and spaces) section with the contact person, spaces, answers and ticket names; the CSV report has an *EntryTickets* column.
* The confirmation email to the vendor lists the spaces (day, times, location), the answers and the ticket names; the organizer notification contains the same.

## API

Vendor spaces are in `GET /extras` with `kind: "vendor"` and a `vendorSpace` object. `POST /bookings` accepts `type: "vendor"` (callsign optional, at least one vendor space in `extras`), a `note` on each extra and a `tickets` list. Bookings show `extras[].note` and `tickets`; `PATCH` can change `tickets`. See [API Reference](API-Reference).

## Privacy

Ticket names are personal data of third parties that the booker supplies. They are kept only with the booking, included in the personal data export of the booking, and erased with it. Tell vendors in your event information that they must have the right to give these names. See [Data Protection](Data-Protection).
