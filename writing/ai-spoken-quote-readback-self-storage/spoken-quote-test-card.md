# Spoken Quote Test Card

Use synthetic accounts and a test phone path. Give one listener the audio and a blank record. Share the expected quote only after collecting their readback.

## Record the release candidate

| Field | Record |
| --- | --- |
| Offer | Facility, quote ID and version, currency and term set |
| Timing | Quote expiry, local date and time, and governing zone |
| Voice path | Speech template, voice, locale, phone route and configuration version |
| Evidence | Speech payload, received audio, interruption markers and listener response |
| Owner | Person who can pause this path and the approved fallback |

## Run the listening test

- [ ] Have the listener recover each amount, billing period, fee type and expiry from audio alone.
- [ ] Interrupt a term halfway through. Verify the repeat includes the amount and its condition.
- [ ] Change facility or expire the quote. Verify the replacement and suppress queued speech from the old version.
- [ ] Transfer to staff. Verify the employee sees the current quote and the customer's outstanding question.

| Result | Next step |
| --- | --- |
| Amount correct, term missed | Fail the case. Review phrasing, grouping and playback. |
| Old term plays after correction | Keep the affected path under review and fix the playback boundary. |
| Playback evidence missing | Record incomplete delivery evidence and check the fallback. |
| Listener recovers all fields | Record the scoped pass and retain the test configuration. |

## Fictional readback

| Term | Expected meaning |
| --- | --- |
| Introductory rent | $49.50 for the first billing period |
| Recurring rent | $89.50 per month after that first period |
| Separate fee | $15, charged once |
| Quote deadline | January 12, 6 p.m. Mountain Time |
