---
title: "When One Storage Unit Becomes Two, Retire the Old Listing First"
author: Jared Mastroianni
intended_slot: 2026-11-27 midday systems
publication_destination: Jared Mastroianni personal authority site
publisher_owner: Master Personal Site Authority
canonical: https://jaredmodstorage.github.io/writing/self-storage-unit-split-inventory-cutover/
hero_image: assets/037-facility-roll-up-door-technician-listening.png
description: "A portfolio procedure for retiring a divided storage unit and releasing its replacements without selling overlapping space."
---

# When One Storage Unit Becomes Two, Retire the Old Listing First

**By Jared Mastroianni**

![Three people talk beside a roll-up storage door in an indoor corridor.](assets/037-facility-roll-up-door-technician-listening.png)

*The facility team verifies the doors and the new layout before the replacement units go on sale. AI-generated editorial illustration.*

<!-- BODY_START -->

In a fictional self-storage portfolio, the team divides a vacant 10×20 into two units marketed as 10×10s. On Monday, the site manager can see two new doors. The web store still offers the old 10×20, and the call center has one of the new units on its list. Each record looks plausible on its own. Together, they offer part of the same space twice.

A conversion like this has a clean physical description and a difficult operating boundary. Different teams control the plan, the work, the rent roll, the sales channels and the door assignments. Someone has to decide which configuration can accept a reservation at a given moment. I would give that decision to the inventory system and make every way of taking a reservation comply with it. The manager still owns the field checks and the release. A cached listing should never be able to make that decision for either of them.

## Keep the old unit in the record

Treat the original unit as a predecessor with its own permanent ID. Keep historical agreements, invoices, service work and reporting attached to that ID. Give each replacement a new ID and link them both to the predecessor and a common conversion record. Keep the number printed on the door as a separate label. A door number may be edited for locally sensible reasons, while a past lease should still point to the unit that existed at the time.

Give the conversion record a stable footprint reference that links the predecessor and the replacements. Use the approved floor plan or an equivalent verified site record to establish which spaces overlap. The footprint may be represented in a database by a group ID for straightforward conversions, with a separate record showing which layouts it can support. For complex changes, use a verified overlap map before attempting a release. The critical rule is that sellable units in incompatible layouts cannot occupy the same footprint at the same time.

Use nominal sizes as commercial labels. Record measured or approved attributes for the replacement units separately, including dimensions as the operator represents them, the correct door, customer access route and any product attributes that matter at that site. A dividing wall, revised layout or different door can affect what a customer can actually use. The mathematics of two nominal sizes cannot certify the physical result. Let the facility lead check the units against the authorized plan and staging records.

## Take the predecessor out of circulation before work starts

Start the conversion with a freeze on new reservations against the original unit. A freeze protects the change window while the team resolves commitments already in the system. Review occupied status, active reservations, holds, draft agreements that can still be accepted and pending channel transactions. Verify the site’s observation of vacancy through its approved process. Deliver every existing customer commitment to an authorized owner for resolution. Leave the conversion blocked until the evidence shows which commitments are closed or reassigned under the operator’s procedures. An empty room can still be promised.

Keep the freeze in the authoritative transaction path. Website checkout, the call center, the facility desk and any other channel that can accept a booking need to respect it. Remove the listing where it appears, but keep the freeze even if every storefront says it was removed. A saved link or a desk screen left open from yesterday can outlive the catalog update. The final booking decision has to check the current unit status and conversion version when it writes the commitment.

Where a partner accepts bookings independently of the authority check, treat it as a separate admission point. Withdraw the predecessor or suspend that affected inventory and verify the effect through that channel. If the partner cannot confirm withdrawal or can continue accepting a paid commitment, keep the replacements on hold. An email that says the update was requested cannot stand in for proof of the booking behavior.

In the fictional portfolio, the planner requests a Friday pause for unit K-214. The regional lead finds a hold with a move-in scheduled for Monday on a separate desk system. The job remains blocked while the customer team resolves that commitment. The construction schedule can be updated. The old commitment cannot simply disappear because a different team has started a project.

Record a cutover time and a named owner for any reservation that had already started but has not finished writing. If the booking commits before the freeze, it becomes a commitment the team has to resolve. If the freeze commits first, the old booking should stop before it can create a charge or confirm access. Where a payment or booking process spans several systems, check the outcome in those systems and assign any unresolved transaction to its owner before proceeding. Telling the customer a booking failed while money is still tied up leaves the hardest part of the job undone.

## Switch the permitted layout in one transaction

Keep a clear sequence. The predecessor moves from active to frozen and then, after field acceptance and commitment checks, to retired. Replacements can be created in advance for work and inspection while their booking state stays on hold. Separate the layout decision from the channel release. At the point the new layout becomes authoritative, lock the conversion group, verify the expected version and retire the predecessor in the same transaction that makes the replacements the current approved layout. A replacement becomes bookable only when its own readiness checks and applicable booking gates have passed.

The [PostgreSQL transactions tutorial](https://www.postgresql.org/docs/18/tutorial-transactions.html) describes all-or-nothing updates within one transactional boundary. That boundary matters because retiring a unit in one write and enabling a conflicting layout in another lets failures leave the state between the two. If using PostgreSQL, its [explicit locking reference](https://www.postgresql.org/docs/18/explicit-locking.html) explains how row-level locks can serialize competing writers. For this design, both the conversion writer and the reservation writer must coordinate on the same footprint record or use an equivalent concurrency control. If only the conversion writer locks it, a booking can still slip in through an unchecked path.

In the fictional example, the manager approves new IDs U-641 and U-642 with door labels K-214A and K-214B. The retirement and layout update commit under the same new version. U-641 passes its own readback. U-642 remains on hold until an access mapping is corrected. The customer can book U-641 through an approved channel, and every attempted booking of the predecessor must be rejected. One replacement’s failed check does not prevent release of its sibling when they are physically independent and the predecessor’s footprint is blocked.

## Test the customer paths after the switch

Commit the change in the source system and record the event to distribute in that same transaction if you manage the integration. A sender can publish the recorded change after the commit. [AWS guidance on the transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) covers the risks of separate writes and the need to handle retries and ordering. Give events a conversion ID and version. A destination that receives a complete snapshot of the affected group can apply the newer version and ignore a replay of an older one. If you send individual field changes instead, a gap in the sequence calls for recovery or a fresh snapshot. A delivered event is evidence of a handoff. A fresh read and a controlled attempt to use the affected workflow show what customers and staff can actually do.

Verify website search, any direct links or saved quotes that can still start booking, the call-center inventory and the manager’s desk. Check that the old choice cannot proceed and that the replacement can be offered with the correct size, door and access mapping. Prefer an authorized test environment or an approved preview mode for the committing step. Check the production information without creating a real rental or charge. Give any independent booking partner an explicit withdrawal and readback requirement.

Have the site lead walk the final assignments before enabling customer access. Match each replacement’s record to its physical door and access provisioning. Verify the correct association for each side rather than treating a successful test on one as proof of the other. In the fictional example, the portfolio team sees two units in the catalog, but the site lead finds that the second replacement still resolves to the wrong door assignment. That is a reason to keep U-642 on hold. Put the exception where the desk can see it so staff can explain what they can offer without improvising around the control.

## Recover without bringing back a room that no longer exists

A failed channel update does not make the old 10×20 physically usable. If a published replacement needs to be taken out of circulation after a bad update, freeze its new admissions and identify any commitments already made. Repair the mapping and verify the relevant paths. Keep the older configuration retired. Reinstating it takes a separate authorized change supported by the physical layout and a review of the current commitments. A database restore should never make an obsolete footprint available just because those rows used to be active.

Keep effective times for the inventory change and record when the release was actually acknowledged. A portfolio view needs to know why units were held, which layout was current and when each replacement became bookable. Keep old agreements and historical reports tied to their original records. If reporting needs the effect of converting one nominal listing into two, report the conversion expressly rather than rewriting earlier inventory or implying new floor area. People reading the report should be able to reconcile it to the physical change without inferring occupancy gains.

Use the **Unit Split Release Card** for one conversion before starting a batch. Name the person who controls the predecessor freeze, the person who verifies the building and the owner of each channel. Test an old checkout, a correct new unit and a replacement that must remain on hold. Trace each result to an owner and a timestamp. The job is complete when the portfolio can show what customers can actually book, how prior commitments were handled and which units remain on hold.

<!-- BODY_END -->
