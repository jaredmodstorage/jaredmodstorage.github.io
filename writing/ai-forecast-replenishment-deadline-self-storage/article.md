---
title: "The AI Predicted a Packing Supply Shortage. Was There Still Time to Restock?"
author: Jared Mastroianni
intended_slot: 2026-11-26 evening AI architecture
publication_destination: Jared Mastroianni personal authority site
publisher_owner: Master Personal Site Authority
canonical: https://jaredmodstorage.github.io/writing/ai-forecast-replenishment-deadline-self-storage/
hero_image: assets/051-ai-development-ai-product-discovery-workshop.png
description: "Evaluate a self-storage forecast at the last time an operator could still act, and keep model accuracy separate from replenishment readiness."
---

# The AI Predicted a Packing Supply Shortage. Was There Still Time to Restock?

**By Jared Mastroianni**

![Four people talk in a facility office with storage doors visible through the windows.](assets/051-ai-development-ai-product-discovery-workshop.png)

*The facility team knows when stock can actually reach the counter. AI-generated editorial illustration.*

<!-- BODY_START -->

In a fictional storage portfolio, the counter at Quarry Row opens at nine on Saturday. The manager expects customers to ask for packing tape and has eighteen sellable rolls on the shelf. A forecasting system flags a shortage for Saturday morning. It turns out to be right. The report arrives Friday at 2:05 p.m., fifteen minutes after the last reliable time to start a stock transfer. By the time the manager sees the alert, the usual way to replenish the counter has already closed.

A forecast can be accurate and arrive too late for the decision it was meant to inform. If the evaluation report gives that warning full credit, it can recommend a model whose best predictions come after the business has run out of choices. I would ask two questions before putting this system in front of a site manager. How well does it forecast demand when the manager can still act? What can the manager do with the information once that window has closed?

## Start with the action and work backward

Write down the customer need and the response in the same place. At fictional Quarry Row, the objective is to have the approved tape item available when the counter opens. The planned response is to ask for a transfer through a scheduled internal van. The manager can verify the destination count, request up to the approved limit and route the request for approval. The warehouse confirms stock and releases the load. The receiving site accepts it and makes it available for sale before opening. Every step has a person and a calendar.

Work backward from the point at which the extra supply must be usable. In this example, the van closes its Friday load at 3 p.m. The work before the cutoff needs 50 minutes for the count, approval and picking, plus 20 minutes of planning margin. The latest start is 1:50 p.m. Friday at the facility’s local time. The available timetable also has to support transport, receiving and shelf placement before Saturday at nine. If it cannot, the van is already an unsuitable response, even at the start of Friday.

This arithmetic is simple. Keeping it current is the operating work. A holiday can move a cutoff. A facility without a receiver Friday evening may need an earlier load. Another site may use an approved supplier with a later order window. Store the cutoff, expected step times, receiving window and approving role for each eligible route, with an effective date. A fallback needs its own feasible schedule and authority. In this design, the system can ask a manager to verify a count or consider an available route without gaining permission to purchase, move inventory or promise availability.

## Give the forecast a narrow, testable meaning

Forecast demand for one defined item and time window. Quarry Row forecasts the number of individual rolls requested between Saturday opening and noon. The input history uses that same item and unit. A case of twelve and a roll are different units. Staff observations about requests the store could not fill need their own records and coverage flags. The sales register tells you what sold. Once the shelf empties, sales alone cannot tell you how many more rolls would have been requested.

Keep demand and availability as separate inputs to the decision. A model can forecast twenty-four requests while the inventory system shows eighteen verified sellable rolls at opening, after any known allocations and before uncertain inbound stock. A planning rule can flag exposure to a shortage. It still needs a current count, and an expected delivery needs its own evidence before it can be treated as shelf stock. Many operational disputes start when a forecast, a count and an unreceived delivery are combined into one number nobody can explain.

Use a forecast distribution or a range the manager can understand, and attach it to the time at which it was available. In the fictional example, the median estimate of twenty-four is a forecast of demand. It does not become a request to move six rolls. An operator who accepts a higher shortage risk may act differently from one who wants a buffer, and another site may need to retain its own supply. The replenishment policy and authorized source owner determine the quantity. The [forecasting toolbox from Hyndman and Athanasopoulos](https://otexts.com/fpp3/toolbox.html) explains prediction intervals and ways to evaluate forecast accuracy at different horizons. Its intervals describe prediction uncertainty under the chosen method. An interval does not express confidence that a driver will arrive.

## Record what the operator could have known

For the decision record, keep distinct timestamps for the data cutoff, forecast issuance, operator availability and action deadline. Suppose the forecasting job finished at 1:40 but its message appeared in the manager’s queue at 2:05. Model output existed at 1:40. The manager could use it at 2:05. The first timestamp helps diagnose the pipeline. The second determines whether the forecast could help the scheduled transfer. Keep the observation or acknowledgement time as well if you need to locate delays between delivery and review.

Use the deadline that applied to the proposed route at that time. Store it alongside the calendar version and the assumptions that made the route feasible. Keep a count snapshot and availability time, and bind each proposal to the forecast version and item. A recalculation after the weekend should be able to show why the Friday card arrived late without replacing Friday’s information with data learned on Saturday. Use consistent timestamps for calculation and display the local deadline with its time zone so the manager knows which clock to use.

Give a proposal a stable key for the site, item, need window and route. A second model run for the same decision can revise an unapproved proposal. It should keep a new issuance time and leave a reference to the version it replaced. If an operator has already approved a transfer, bring any material change back to that person instead of creating another request for the same shelf. The manager needs one place to see the current decision and a record of what was visible when the first request was approved. Take the same approach when two routes could serve one need. Show the alternatives together and record the selected route so a later warning cannot open a second transfer on its own.

If a forecast reaches the queue after the cutoff, label the scheduled transfer unavailable. Preserve the warning as planning evidence and present any authorized fallback separately for human review. The operator may verify the count, use the next feasible replenishment window or confirm an approved substitute. A late event should not leave a prominent action button for a route people can no longer use. Likewise, a proposal delivered early still needs an authorized decision and a fresh check that stock, staff and the route remain available.

An actionable queue entry therefore needs more than “high shortage risk.” It needs the location and item, the forecast window, demand estimate, verified stock or a count request, the latest start and the specific decision open to the reader. Keep proposed, approved, dispatched, received and shelf-ready as separate states. If the manager asks for the transfer before cutoff and the stock never reaches the shelf, the forecast can still have been timely. The subsequent failure belongs to execution and needs its own owner.

## Score the forecasts at the decision point

Evaluate the model using only information that would have been available before the actual deadlines. Replay previous weekends in date order. At each origin, reconstruct the input delays and use only information available then. Use the last eligible forecast delivered by the start deadline, under the same route and evidence rules used in operation. Compare it with a simple baseline at the same horizon, such as the last comparable Saturday’s recorded demand. Both methods need the same evaluation windows and outcome coverage. If the model wins only with data that arrived later, the comparison does not support using it for this decision.

Assemble the denominator from scheduled business decisions, including occasions when the forecast job failed or delivered nothing before cutoff. Explain exclusions such as missing demand observations after a stockout. Track timely signal availability across all scheduled decisions separately from predictive error on the measurable subset. As an additional decision measure, among observable windows in which demand exceeded verified opening stock before any possible replenishment, report how often an advance warning was visible before the relevant action deadline. Use a shadow test or a clearly defined stock reference if interventions change opening availability, and report the reference. Do not label a weekend “shortage avoided” just because the system recommended a transfer and later sales were fulfilled.

The [NIST AI Risk Management Framework core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) calls for monitoring system behavior in production and interpreting results in their deployment context. For this workflow, I would review forecast error, percentage of scheduled decisions with a timely valid forecast, and whether approved responses reached shelf-ready status by the service deadline. Each measure has a different denominator. An improving demand estimate can coincide with worsening queue delays or with a van route that no longer reaches the site in time. Separating the measures tells the team which problem it has.

Return to the fictional Friday and compare two delivery times for the same twenty-four-roll estimate. Had it been visible at 1:20, the manager would have had thirty minutes before the latest start. It could have prompted a count check and an approval request if the route still worked. The 2:05 warning missed that deadline by fifteen minutes. In the example, Saturday’s observed demand is twenty-five rolls, including separately recorded unfilled requests. The late forecast missed by one roll and did not support the Friday van decision. That is a good prediction and a late warning on the same record. It is also a reason to investigate delivery or change the forecast schedule before automatically asking the model team for better accuracy.

## Start with one route and one deadline

Use the **Forecast Action Window Worksheet** for one item, one receiving facility and one replenishment route. Ask the store manager, warehouse and person responsible for the model to confirm the latest start together. Walk through a normal Friday, an early closing day and a delay at each step. Run the forecast without letting it move stock, and record when the recommendation would actually have reached an authorized person. Review cases with timely warnings, cases with late warnings and cases without any warning. A good sample lets the team see normal days as well as failures.

After that review, decide which outcomes warrant changes. If forecasts arrive too late because a source updates after the deadline, compare a version using earlier evidence with the baseline. If the forecast exists early but the queue holds it, look at routing and delivery. If the approved transfers are timely but stock sits in a receiving area past opening, check who owns shelf placement. Assign those changes to different people. One forecast score cannot tell all three teams what to fix.

The customer needs to know whether the supply is there when they arrive. The operator needs to know whether there is still a decision to make and who owns it. Start with a forecast that can reach that decision in time, verify the work that follows and keep the evidence of each on the record.

<!-- BODY_END -->
