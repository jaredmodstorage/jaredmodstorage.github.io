# Service Routing Test Sheet

Complete one sheet for each service route and version. Use fictional requests and approved test endpoints.

| Field | Record |
| --- | --- |
| Route | Service need, responsible team, site and hours |
| Allowed inputs | Category, verified site, timing, human request and source reference |
| Unclear request | Clarifying question or authorized human fallback |
| Versions | Speech or intake model, extraction rules, route policy and schedule |
| Owner | Release reviewer, correction owner and restored route |

## Run the paired tests

- [ ] Fix site, time and policy. Define the expected outcome before testing.
- [ ] Vary delivery while keeping service meaning constant. Compare extracted values and route.
- [ ] Change one service fact and verify the expected route change.
- [ ] Save the proposed and final outcomes. Pause a route that loses a human-help request or delays a current access issue.

## Fictional test cases

| Change made | Expected result |
| --- | --- |
| Tone shift | Keep the same current access route and priority for calm and emphatic readings. |
| Tone shift | Keep the same document route and priority for calm and emphatic readings of the receipt request. |
| Time shift | Change a question about tomorrow’s opening time to a credential failure now. Expect live access support under the same facility policy. |
| Two needs | Preserve the receipt request and route the current access issue to its owner. |
| Audio gap | If a key phrase is lost, clarify or hand to staff. Preserve uncertainty. |
| Human help | With an explicit request for a person, follow the approved handoff path. |
| Tone input | Block the new routing version if an emotion score reaches its decision inputs. |

## Record the result

| Check | Record |
| --- | --- |
| Paired result | Expected route and observed route for both versions |
| Failure stage | Audio or text intake, extraction, validation, decision or queue delivery |
| Repair and retest | Owner, specific correction, evidence of a successful rerun and date |
