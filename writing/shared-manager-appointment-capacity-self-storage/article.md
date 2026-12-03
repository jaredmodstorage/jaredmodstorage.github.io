---
title: "Stop Double-Booking the Manager Who Covers Two Storage Sites"
author: Jared Mastroianni
intended_slot: 2026-11-28 midday systems
publication_destination: Jared Mastroianni personal authority site
publisher_owner: Master Personal Site Authority
canonical: https://jaredmodstorage.github.io/writing/shared-manager-appointment-capacity-self-storage/
hero_image: assets/036-facility-customer-unit-tour.png
description: "A booking control and test sheet for storage operators whose staff cover appointments at more than one facility."
---

# Stop Double-Booking the Manager Who Covers Two Storage Sites

**By Jared Mastroianni**

![A group talks beside an open storage unit in an indoor corridor.](assets/036-facility-customer-unit-tour.png)

*A scheduled tour depends on someone being there to meet the customer. AI-generated editorial illustration.*

<!-- BODY_START -->

In a fictional storage portfolio, the online scheduler confirms a 10:00 a.m. tour at Pine Yard. Two minutes later, the call center confirms a 10:30 a.m. walkthrough at Canal Court. Each property has an opening in its calendar. On Tuesday mornings, though, one manager handles both sites. The first tour runs to 10:25, and the manager needs another 25 minutes to finish up and get to the second property. The second customer is already on the way.

Both confirmations can be perfectly formatted and still be wrong. The business offered one person's time twice. Reviewing the staffing roster at the end of the week might explain the conflict. The place to prevent it is the moment a channel tells the customer their appointment is confirmed.

If you share staff across properties, make every confirmation consume a specific block of staff time in one authoritative schedule. That applies to the web form, the call center and the employee standing at the front desk. How you implement it can range from fixed site blocks and one dispatcher to a booking system that checks and reserves capacity in the same transaction.

## Define what a booking consumes

Start with the appointments that require someone to be physically present. A guided tour, a move-in that requires in-person help and a scheduled meeting about a unit may use the same employee. A reservation for a unit answers a different question. It holds inventory under the operator's rules. If the customer also needs to meet someone, book that service separately and tie the records together. The customer can have an inventory reservation and still be waiting for an appointment time.

For each appointment type, record the service, facility, customer-facing start time, planned duration and staff role needed. Then determine when that role is actually occupied. Include preparation and closeout where they consume staff time. For someone covering multiple locations, add a travel allowance between assignments. Derive the allowance from the route and your operating conditions. A single minimum can work for a small cluster, but a schedule that crosses town may need different allowances by site pair or time of day.

Use the same staff identifier across sites. One person listed as Pine Yard Manager on the web and Canal Court Coverage in the phone scheduler still has one schedule. For a service that either of two staff members can perform, choose an eligible available person when accepting the booking, or reserve a genuine shared resource with known capacity. Verify the person can perform the service at that site. A free employee with no approved way to cover that property does not give the desk another appointment to offer.

In the fictional example, Pine Yard's tour consumes 10:00 through 10:25. Five minutes of closeout and twenty minutes of travel put the earliest Canal Court start at 10:50, assuming no additional setup there. Canal Court can offer 10:50 only if its service window permits it and the next commitment still fits. The same check applies when inserting a booking between two existing appointments. A new visit can fit after the first and still make the third one impossible.

## Make every channel reserve the same capacity

A schedule view helps someone find a time. A confirmation needs a booking record that has actually claimed it. Website pages may stay open while a caller is speaking to the desk. Checking both screens five minutes apart tells you little about what happens when they submit at nearly the same time.

For a small operation, assign a single dispatcher to create staff-assisted bookings during the pilot. Publish only those self-service times backed by dedicated staff blocks if the web channel cannot share the dispatcher's booking control. Route other inquiries through a clearly labeled appointment request. Give staff one place to see open requests and one owner to act on them so a caller hears when to expect an answer.

If several channels can confirm directly, send them through one booking service. At the point of confirmation, check the staff member, site, active blocks and neighboring appointments against the latest record. Commit the reservation and its staff time together before telling the customer it is confirmed. Give each booking request a stable reference before the first attempt. Return the recorded result when the channel retries that reference after a timeout. Otherwise a caller can receive two confirmations from one click or a desk employee can accidentally create another booking while trying to recover the first.

A database can add a final overlap check. PostgreSQL documents an exclusion constraint that can reject overlapping ranges for the same resource. For a storage schedule, the staff identifier spans all sites. That constraint can catch two overlapping staff commitments, while your scheduling rules still need to account for travel. With fixed buffers you can include them in the occupied interval. With site-pair travel, validate both neighbors while serializing changes to that employee's schedule so a simultaneous booking cannot invalidate the calculation. Use the simplest approach that your team can test and maintain. [PostgreSQL 18 documentation on range constraints](https://www.postgresql.org/docs/18/rangetypes.html#RANGETYPES-CONSTRAINT)

Treat a held time as a separate commitment with a short, explicit expiry. The same control must check and reserve capacity for both a hold and a direct booking. Promote a held slot only while it is valid. At expiry, release it through that same authority. A new request should be able to reclaim the time even if the background cleanup has yet to run. A retry after expiry must check availability again. Show the desk whether a customer asked for a time, held it or received a confirmation. A person seeing that distinction can set a clear expectation during the first call.

## Check what the booking page can actually see

Keep the staffing calendar and booking authority in agreement. There is a difference between putting a visit on someone's calendar and having that visit block the slot offered to a customer. The iCalendar specification provides a property that determines whether an event participates in busy-time searches. If the team's tool supports those calendar states, verify that travel and appointment blocks show up as busy to the offering channels. [IETF RFC 5545, Time Transparency](https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.2.7)

Read the configuration for your platform, then test the experience outside the administrator's account. Microsoft documents a setting that makes staff calendar availability affect Shared Bookings, along with a limitation on free/busy sharing for staff outside the same Microsoft 365 tenant. Treat that guidance as a reason to test coverage in your actual setup. Ask two employees to attempt a conflicting booking through different channels. Check the result in the booking record, the staff schedule and the customer confirmation. A calendar that looks right to a supervisor can still leave an external page offering the wrong time. [Microsoft Learn, Add team members to Bookings](https://learn.microsoft.com/en-us/microsoft-365/bookings/add-staff?view=o365-worldwide)

Give the system a defined response when the schedule is unavailable or a cross-site channel cannot write back. A useful default is to accept a request with a callback time and reserve confirmation for the point at which the authoritative schedule is available. If a particular staff member or service is affected, limit the pause to that scope. Preserve appointments already confirmed, and give the dispatcher a readable list of commitments that need attention. A separate spreadsheet that allows a second person to confirm the same hour will bring the conflict back as soon as the office gets busy.

## Move a booking without losing the customer

An appointment can go wrong after a valid confirmation. A manager calls out, a first visit runs long, or a planned transfer between sites becomes unrealistic. Put a named role on the recovery queue. That person should see the facility, confirmed time, assigned employee, next appointment and any qualified backup at the affected site. Give them enough time to reach people before they leave for the appointment.

Reassignment is a capacity change. Check the backup against the new location, service and travel commitments before changing the assignment. For a time or site change, keep the original commitment visible while arranging the replacement. Record both the new booking state and the result of the customer contact. If no one has reached the customer, the original instructions may still send them to the front door. Give the site team the latest agreed instructions and a path for helping anyone who arrives using the earlier confirmation.

Keep the changes attached to the same appointment reference so the call center and local team can see what happened. If the customer agrees to a different time, claim the replacement slot and release the old one as one controlled change. If you cannot claim the replacement, keep the original record and route the case for recovery. If the original is impossible, explicitly flag that fact for the desk. A canceled appointment should free staff time once. A replayed cancellation should leave any subsequent booking alone.

## Run a two-site booking test

Use the **Shared Manager Booking Test Sheet** to check one employee, two facilities and every channel that can confirm an appointment. Begin with the fictional Pine Yard and Canal Court sequence, then substitute two real sites and a test staff account. Do the collision test with two people submitting near the same time. Test a repeat of the winning request, a staff substitution, and a missing calendar feed. Use test contact information and verify the result in each customer-facing channel.

I would review confirmed appointments that conflict, requests awaiting confirmation, and changes the team has yet to communicate. Review conflicts by appointment and staff record, even if several channels report the same incident. In the first few weeks, look at how much of the problem comes from travel estimates, a channel that can confirm independently, or assignments that stayed live after coverage changed. The fix will differ depending on which of those caused the booking to fail.

A customer arranging a storage visit is choosing when to take time away from the rest of their day. The booking should mean that the right person can be at the right property when the customer arrives. If you can prove that for one manager who covers two sites, you have a useful test for every new facility or booking channel you add.

<!-- BODY_END -->
