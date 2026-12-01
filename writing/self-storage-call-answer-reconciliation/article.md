---
title: "The Phone Report Says Answered. Did the Caller Reach a Person?"
author: Jared Mastroianni
intended_slot: 2026-11-26 midday systems
publication_destination: Jared Mastroianni personal authority site
publisher_owner: Master Personal Site Authority
canonical: https://jaredmodstorage.github.io/writing/self-storage-call-answer-reconciliation/
hero_image: assets/033-facility-front-counter-customer-conversation.png
description: "Reconcile phone menus, queues and transfers into one record per inbound call before comparing self-storage service across facilities."
---

# The Phone Report Says Answered. Did the Caller Reach a Person?

**By Jared Mastroianni**

![Three people speak across a self-storage front counter.](assets/033-facility-front-counter-customer-conversation.png)

*The first person a customer reaches may work at a facility or serve several sites. AI-generated editorial illustration.*

<!-- BODY_START -->

In a fictional call, a storage customer needs to confirm where her movers can unload. The phone menu picks up, sends her to a shared queue and eventually offers voicemail. The provider report shows a completed call. An operator who reads that as an answered customer question can go a whole week without noticing what happened at that facility.

Consider a fictional portfolio that routes some calls to the facility desk and others to a regional team. Two sites use the same overflow service. At the first site, the menu sends a caller who asks for a person directly to the queue. At the second, it rings the desk first and then tries overflow. The regional manager wants a common answer rate so she can decide where to change coverage. Before anyone moves a shift, she needs one count per inbound call and a reliable way to tell which callers actually reached a person.

## Decide which customer question the metric answers

I would start with a narrow question. Among inbound callers known to be seeking live help, how many reached a person on that call? Define the denominator with observable routing events. Choosing the option for a person, entering a staffed queue or reaching a verified direct-to-desk route can establish eligibility. Record which events establish it for each route. When a site starts ringing the desk without an intervening menu, that branch needs its own evidence that calls were offered to staff.

A caller who enters the queue and hangs up before someone answers remains in the denominator. A caller who completes an automated branch with no evidence of seeking live help stays outside it. Keep callers who leave before their intent becomes observable in a separate group. Some may have wanted a person. If a new menu causes more callers to leave before reaching the live-help option, a stable answer rate can hide the change. Show that early-exit count beside the rate.

Set the attribution rule before you look at the results. For the site’s customer-facing service measure, use the originating facility identified from the number dialed or an explicit facility choice, under the routing configuration that applied when the call started. Record the responding team separately. A central employee can answer on behalf of a site without moving that call into a central-office facility bucket. A shared number without a confirmed site stays in a shared-service bucket. Assigning those calls by a later guess would give some sites work they never received.

Keep the hours visible. Separate calls placed during the site’s published live-help hours from those placed outside them, using the correct schedule for that site and date. An after-hours support promise can have its own group. A facility that offers live help for more hours should still be able to show what happened when customers used those hours.

## Link the call records before you count

A single inbound call can create multiple technical records as it passes through the menu, an agent queue, a transfer or an outside number. [Twilio’s Call resource documentation](https://www.twilio.com/docs/voice/api/call-resource) explains that its completed state can include a connection to a person, a phone menu or voicemail. That status helps describe a connection. It cannot decide who was on the other end.

Start from the incoming record and attach related segments using documented identifiers. [Amazon Connect’s contact record model](https://docs.aws.amazon.com/connect/latest/adminguide/ctr-data-model.html) describes contact identifiers and agent connection fields. Its [guide to identifying transfers and conferences](https://docs.aws.amazon.com/connect/latest/adminguide/identify-conferences-transfers.html) shows how related records can describe a single interaction. These are examples of evidence a team can map. Test your own routing paths before promoting any provider field to a portfolio definition.

Keep one inbound record for reporting and preserve the segment records underneath it. Store the dialed number’s approved facility mapping, the first recorded request for a person, the leg that supports the first confirmed caller-to-human connection and the final disposition. Log which mapping version produced the interpretation. A transfer to a second employee can count in a transfer measure, but it never earns the original call a second answer.

A connection record needs context. An agent answering an internal consultation while the original caller remains on hold has joined the workflow. That event alone cannot prove the caller spoke with the second agent. An outside number can accept a forwarded call and play voicemail without exposing a verified connection to staff. Require a source that supports the connection between the caller and a person for the specific branch. When the evidence ends at the forwarding boundary, classify the outcome as unknown and record where visibility stopped.

The record does not usually need a transcript or the customer’s name. A restricted interaction ID, route and verified event times can be enough for reconciliation. Give supervisors the reference needed to trace an exception, while keeping callback details in the system that owns the customer relationship. A second inbound call is a new attempt even if it comes from the same number. If you want a repeat-call measure, define it separately and use an authorized linking method.

## Reconcile a period before comparing sites

In the fictional portfolio, the team starts with 120 inbound attempts. The routing trail verifies 12 completed automated-only calls and shows eight callers leaving before intent could be determined. That leaves 100 calls known to be seeking live help. Of those, 64 have evidence of a human connection, 16 end in the queue, 10 reach voicemail without a live answer, six accept a callback without reaching a person on the original call, and four have a missing outcome beyond an overflow boundary.

The five live-help dispositions add to 100. The report can say 64 out of 100 reached a person with verified evidence, and four outcomes are unresolved. If all four eventually prove to have reached a person, the rate for those 100 calls would be 68 percent. That range only describes the missing outcomes within the known live-help group. It says nothing about whether the eight early exits would have asked for help. A separate transport report might show 112 completed inbound records out of 120. There is no valid subtraction that turns 112 into the count of people served.

Keep the three outcomes that usually get blurred in the discussion apart. A verified first human connection counts once even if a later transfer fails. A caller accepting a callback has taken a different path, and the eventual callback belongs in a follow-up measure that links back to the original call. A voicemail connection establishes where the call went. It cannot establish that the caller left a recording or that staff responded. Capture those events separately when the source supports them.

Agree on precedence when several events occur on the same call. If the caller reached a person and later left a voicemail for another department, report a live answer and record the voicemail as a downstream event. With no confirmed human connection, classify the route by the last evidenced outcome that accounts for the end of the original call. A queue exit that is followed by a verified voicemail leg belongs with voicemail. When the record stops at a transfer with no observed destination or disconnect outcome, leave it unknown. This keeps one disposition per attempt without stripping out the activity that explains it.

Before putting two sites on the same row of a regional review, check what portion of each site’s traffic can support those rules. A line that ends at an outside answering service may show a far larger unknown share than one handled entirely in a single system. Put the unresolved count next to each rate and hold the comparison if the missing outcomes could change the decision.

Give the measure a repeatable close. Agree on when traffic from each provider is expected to be complete and define how late segment updates are handled. Reconcile the inbound roster against source volumes for the same location and time window. Deduplicate provider retries and repeated exports by the documented record key rather than dropping all rows that have the same number and time. Retain orphan segments in an exception count. An unidentified segment may explain a missing outcome, but the closest match by time is insufficient to close a live-help record.

Keep the published report reproducible while corrections arrive. Record the reporting cutoff and mapping version, and keep the prior snapshot when you restate. For a newly available overflow feed, compare an overlapping sample using the old and new mappings. If unknowns become visible handoffs, explain how much of the change came from better evidence before interpreting it as a service change. A missing provider window belongs on the dashboard as a coverage gap. It should never silently shrink the denominator.

## Give the exceptions to the people who can fix them

The **Inbound Call Reconciliation Sheet** gives regional operators a way to reconcile a period and decide whether two sites can be compared. Start with one receiving line, one week and a small set of known paths: a direct human answer, an abandoned queue call, voicemail, an accepted callback, and a warm transfer. Use authorized test calls without customer data. Follow each root record to the relevant segments and make sure the report lands on the disposition you observed. Include an outside forwarding route if that is part of normal business.

Route exceptions according to what can change. Send missing segments and broken IDs to the data or telephony owner. Give a cluster of known queue exits to the person who owns staffing and overflow for that time. Send a high rate of exits before callers can ask for help to the person who can review the menu. A central answer followed by an unsuccessful local transfer should have its own follow-up, especially when the customer needed an on-site decision the regional team could not make. An overall rate can be healthy while that handoff regularly fails.

Before changing a schedule, choose one place where the evidence points to an operating problem, make the specific change and watch the volume and outcomes on that branch over a comparable period. Change the overflow trigger if a live path is ending in voicemail. Change the office and central handoff if calls are reaching a person but repeatedly getting stuck on a transfer. A useful portfolio report should tell a manager what happened, where it happened and which team can improve the next customer’s chance of getting help.

<!-- BODY_END -->
