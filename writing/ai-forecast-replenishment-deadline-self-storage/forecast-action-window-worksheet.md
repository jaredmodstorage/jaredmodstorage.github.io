# Forecast Action Window Worksheet

Use one record per facility, item, service window and proposed route. Record local display times and source timestamps.

| Field | Record |
| --- | --- |
| Service need | Facility, SKU and unit, forecast demand window, time stock must be shelf-ready |
| Route | Approved source and receiver, calendar version, load or order cutoff |
| Latest start | Work minutes before the cutoff, margin, earliest applicable cutoff and latest start |
| Forecast | Model, origin, data cutoff, estimate or interval, eligibility and operator availability time |
| Stock | Verified sellable count, time checked, allocations and separate unreceived stock |
| Decision | Open response or fallback, approving role, approval timestamp and outcome |

## Test the action window

- [ ] Work backward through load, transport, receiving and shelf placement.
- [ ] Verify current inventory, the calendar, route capacity and who can authorize the action.
- [ ] Preserve the forecast delivery time and the deadline that applied at that time.
- [ ] Record prediction error, warning timeliness and execution outcomes separately.

| Condition | Assignment |
| --- | --- |
| Timely warning | Route to an authorized manager. Verify stock and route feasibility. |
| Late warning | Keep as planning evidence. Offer only an approved, still-feasible alternative for review. |
| Missing forecast | Keep this decision in the availability measure. Review the ordinary plan. |
| Stockout data gap | Mark demand coverage incomplete. Never infer zero unfilled requests. |
| Timely approval, late shelf placement | Track the execution exception with the receiving or transport owner. |

## Fictional Friday example

| Item | Value |
| --- | --- |
| Stock and forecast | 18 sellable rolls. Median predicted demand is 24 rolls. |
| Need | Shelf-ready by Saturday 9 a.m. local time. |
| Deadline | Friday 3 p.m. load cutoff less 50 minutes of work and 20 minutes of margin gives 1:50 p.m. |
| Available at 1:20 p.m. | 30 minutes until latest start. Verify counts and route before requesting authorization. |
| Available at 2:05 p.m. | 15 minutes late for the van route. Review only viable alternatives. |
| Outcome | 25 requested rolls in the fictional observed window. The 24-roll forecast misses by one roll. Timeliness remains a separate result. |
