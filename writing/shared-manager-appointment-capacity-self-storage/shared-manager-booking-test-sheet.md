# Shared Manager Booking Test Sheet

Choose two facilities, one test employee and every channel that can confirm their appointments. Use test contact details and keep the recorded booking references.

## Capture the setup

| Record | Fill in |
| --- | --- |
| Scope | Two site IDs and their local time zones |
| Staff | Shared staff ID, service permissions and qualified backup |
| Windows | Service duration, closeout and travel by site pair |
| Channels | Web, phone and desk paths, booking authority and fallback owner |
| Readback | Booking reference, customer message, staff schedule and time checked |

## Run the release checks

- [ ] Block travel and closeout. Verify that every offering channel reflects the occupied time.
- [ ] Submit overlapping appointments through two channels. Verify one commits and the other receives an alternative or stays unconfirmed.
- [ ] Retry the winning request. Verify that it returns the same booking reference. Cancel a test booking and replay the cancellation.
- [ ] Remove availability and test reassignment. Verify reassignment to a qualified backup or an open recovery case. Record who owns customer contact.

| Test | Expected result |
| --- | --- |
| Hold expiry | A fresh request can claim the released time. The expired hold cannot confirm it. |
| Calendar unavailable | A request and callback owner are recorded. No confirmation is issued for the unverified slot. |
| Insert between sites | Both travel gaps fit before a confirmation is recorded. |
| Repeated cancel | The original booking stays canceled. Any new booking in the slot is unaffected. |

## Fictional example

All times are local and both fictional sites use the same time zone.

| Attempt | Expected result |
| --- | --- |
| Pine Yard, 10:00 | Tour ends at 10:25. Closeout ends at 10:30. |
| Canal Court, 10:30 | Decline this time for the same person. Travel occupies 10:30 to 10:50. |
| Canal Court, 10:50 | Offer only if the site and the following assignment permit it. |
