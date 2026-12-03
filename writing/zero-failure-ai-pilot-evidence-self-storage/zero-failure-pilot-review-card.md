# Zero-Failure Pilot Review Card

Use this card with a named release owner and the case ledger. The calculation applies to zero observed errors, a fixed evaluation plan, independent trials and a defensible common failure probability for the stated population.

## Write down the test

| Field | Record |
| --- | --- |
| Release | Workflow, eligible sites, channels, hours and level of human review |
| Failure | One scored event and the evidence needed to judge it |
| Unit | Incident ID and grouping for related reports |
| Build | Model, prompt, mapping, source and rubric versions |
| Plan | Fixed sample size, one-sided confidence, upper limit and coverage gate |

## Check the record before using the bound

- [ ] Reconcile eligible cases, scorable drafts, abstentions, technical failures and unresolved reviews.
- [ ] Check for repeat incidents and site or event clustering. Keep challenge cases separate from the rate sample.
- [ ] Verify observed failures and the frozen test plan. Apply the zero-failure calculation only when its conditions hold.
- [ ] Test the supervisor view, downstream verification field and manual review fallback. Name the release and pause owners.

| Finding | Decision |
| --- | --- |
| Bound meets limit | Consider the requested scope after coverage and workflow checks pass. |
| Bound exceeds limit | Keep review, narrow the scope or gather fresh planned evidence. |
| Dependence unclear | Withhold the simple bound or use an analysis suitable for the design. |
| Critical error found | Preserve the case and follow the agreed pause and review policy. |

## Fictional calculation

The pilot scores first drafts for distinct, eligible incidents. The test targets unsupported on-site verification claims. All numbers below are fictional planning or pilot examples.

| Zero-error sample | One-sided 95% upper bound |
| --- | --- |
| 60 | 4.87%. Insufficient for the fictional 1% limit. |
| 299 | Just under 1%. Minimum qualifying size under this plan. |
| 300 | 0.99%. Check scope, coverage and operating safeguards before any release decision. |

For zero errors in n qualifying trials, compute the bound as 1 − 0.05 raised to the power (1/n).
