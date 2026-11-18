# Check-in and Reports

The report and check-in tool is at `<your site>/report` and uses the same sign-in as the booking admin (your admin account and its second factor, see [Admin Accounts and 2FA](Admin-Accounts-and-2FA)). It is meant for the team at the venue and works on a laptop or tablet. Its labels are partly Finnish.

| Button | Use |
| --- | --- |
| Hotellilista (hotel list) | Guests grouped by room, with room numbers, extra nights and meals. Print or save as PDF for the hotel before the event. |
| Sisäänkirjautuminen (check-in) | Search a guest by callsign, name or booking reference and open a printable confirmation slip with what they owe at arrival. **Tee sisäänkirjaus ja tulosta vahvistus** (check in and print) sets the status to `CHECKED_IN` and opens the slip; **Tulosta vahvistus** only prints the slip. |
| Yhteenveto (summary) | Totals and meal counts for catering. |
| CSV | Download of the guest list (spreadsheet formulas are neutralized). |
| PDF | Opens the browser's print dialog; choose **Save as PDF**. |

Check-in is easier if you prepare first: assign room numbers (Edit booking), check payment status, and mark organizers with the staff flag.

## Other exports

* The booking admin's **Export CSV** has every field of every booking.
* The [API](API-Reference) offers CSV and JSON exports of bookings, extras and accommodation, for example for a nightly copy into a spreadsheet ([API Examples](API-Examples)).

Exports contain personal data. Delete them when you run the event shutdown ([Data Protection](Data-Protection)).
