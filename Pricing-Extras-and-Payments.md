# Pricing, Extras and Payments

## Pricing (setup page)

Edit the values in the **Pricing** card and press **Save pricing**: full board per person, camper van per night, tent (whole event), single bed price and number of single-bed slots (0 = off), meeting fee for the full event and for a single day, and the price of each room type (whole room). Amounts are in the event's native currency.

**Existing bookings keep their stored price.** After changing prices, press **Recalculate prices** to recalculate every active booking (`CONFIRMED`, `CHECKED_IN`, `NEEDS_ATTENTION`). Guests are not emailed by this action. Editing a single booking recalculates only that booking.

## Currencies

The event has one **native currency** (Event setup, group *Currency*, default EUR). Enter all prices in it. It is what guests pay and what appears in emails, reports and exports. Existing prices are **not** converted when you change it.

To help guests from other countries, add **extra currencies** in the same group (for example `USD, GBP`). A guest can pick one on the booking form and sees an approximate total marked with ≈. The booking and the payment stay in the native currency; the confirmation email repeats the approximate amount with the rate used.

Set the rates in the **Currencies** card (1 native unit = X of the other currency). Type them in, or press **Fetch ECB rates** to load the European Central Bank's daily reference rates. Rates marked **Keep (manual)** are not overwritten by the fetch. A currency without a rate is not offered to guests. A native currency the ECB does not publish gives a clear error when fetching.

## Extras

The **Extras** card lists optional things guests can add: a dinner, an excursion, a workshop.

| Field | Meaning |
| --- | --- |
| Id | Letters, digits and `-`, up to 12 characters; fixed once saved |
| Name, description | Shown to guests; translatable in the Translations card |
| Price | In the native currency (0 = free) |
| Max per booking | How many one guest can take |
| Capacity | Total available (0 = unlimited) |
| Sign-up closes | Last day it can be chosen (empty = as long as registration is open) |
| On | Untick to hide an extra without deleting it |

Flea market tables, trunk sales and booths are not extras: they have their own card, see [Vendor Spaces](Vendor-Spaces).

Guests tick what they want when they register and the price is added to the total. The name and unit price are copied into each booking, so later price changes do not alter existing bookings until you use *Recalculate prices*. Cancelled bookings free their capacity. The dashboard shows totals per extra, which is what you order for catering. In *Edit booking* the organizer can change the chosen extras; the price is recalculated and the capacity limit is not enforced for the organizer.

## Payment status and how guests pay

Every booking has a payment status:

| Status | Meaning |
| --- | --- |
| `UNPAID` | Not paid yet (default) |
| `PAID` | Paid. The time it was marked paid is recorded. |
| `WAIVED` | Nothing to pay. A booking whose total is 0 is `WAIVED` automatically. |

Click the payment badge in the bookings table to toggle between unpaid and paid, for example when a guest has paid at the door. Other systems can change it through the [API](API-Reference), and a webhook (`booking.paid`) tells other systems when it changes.

The text *How guests pay* (Event setup, group *Payments*) is shown on the booking page and in the confirmation email. Online payment inside the booking system (Stripe, SumUp) is **not built in yet**: collect the money your usual way (bank transfer, cash or card at the door, invoice) and mark the bookings paid.
