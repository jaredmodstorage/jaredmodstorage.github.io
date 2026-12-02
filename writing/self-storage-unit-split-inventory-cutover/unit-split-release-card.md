# Unit Split Release Card

Use one card per footprint. The authoritative admission check must reject bookings against a frozen or retired predecessor.

| Record | Include |
| --- | --- |
| Conversion | Site, footprint and approval references, effective time and version |
| Old unit | Permanent ID, door label, current state, vacancy check, unresolved commitments |
| New units | New IDs and exact door labels, field approval, attributes and readiness per unit |
| Authority | Freeze owner, field verifier, release owner and each booking channel owner |

## Run the cutover

- [ ] Freeze admission on the old unit and resolve every existing customer commitment.
- [ ] Verify the new physical layout, doors and access assignments with the facility lead.
- [ ] Commit retirement and layout change together. Keep replacements held until their release checks pass.
- [ ] Verify stale paths and partner withdrawal. Check each live replacement through its configured booking path.

| Test | Expected result |
| --- | --- |
| Old saved offer | No booking or payment can proceed for the retired predecessor. |
| Desk race | A booking and layout change serialize against the same footprint. |
| Ready unit | Correct ID, door and offered attributes; booking can proceed in the approved test. |
| Held unit | No booking or access release while the issue remains open. |
| Late catalog event | Older version cannot reopen the predecessor. |
| Release failure | Freeze the affected listing and reconcile commitments. Restore only a verified physical configuration. |

## Fictional example

| Unit | Release result |
| --- | --- |
| Old K-214 | Hold resolved before work. Old ID retained. Retired at the same layout change that establishes the replacements. |
| U-641 / K-214A | Field and channel checks pass. Released for booking. |
| U-642 / K-214B | Door mapping incorrect. Remains held until corrected and verified. |
