# Inbound Call Reconciliation Sheet

Use one row per original inbound call. Store restricted identifiers and event references rather than recording content or customer details here.

| Field | Record |
| --- | --- |
| Inbound ID | Source, instance, inbound key, received time, reporting window |
| Site and hours | Number or explicit selection, facility or shared line, mapping version, local hours group |
| Live-help evidence | Menu choice, staffed queue entry, verified direct route or unresolved intent |
| Connection evidence | First verified caller-to-human event, time, responding team and supporting leg |
| Final disposition | Live answer, queue exit, voicemail, callback accepted, outcome unknown, automated only, or intent unknown |
| Exceptions | Transfer result, missing segment, owner and due time |

## Reconcile the reporting window

- [ ] Reconcile inbound source totals and check that provider windows are complete.
- [ ] Attach links by documented IDs, deduplicate repeated imports and disclose orphan segments.
- [ ] Count each eligible inbound attempt once. Report uncertain outcomes and early exits explicitly.
- [ ] Keep transfer outcomes, callback resolution and automated-only calls as distinct measures.

| Test path | Expected result |
| --- | --- |
| Person followed by failed transfer | One verified live answer. Flag the failed transfer separately. |
| Queue to voicemail | No verified live answer. Classify as voicemail when the source proves the route. |
| Accepted callback | No verified live answer on the original call. Track the eventual outcome separately. |
| Unobservable external forwarding | Keep as unresolved unless evidence establishes the result. |
| Call leaves before asking for help | Report as intent unknown. Keep it visible beside the live-help rate. |

## Fictional reconciliation

| Disposition | Count |
| --- | --- |
| Automated only / intent unknown | 12 / 8 |
| Known live-help inbound attempts | 100 |
| Verified person / queue exit / voicemail | 64 / 16 / 10 |
| Callback accepted / unknown outcome | 6 / 4 |

Total inbound attempts: 120. Confirmed human answer among known live-help attempts: 64%. With four unknown outcomes the fictional upper bound for that same group is 68%. The intent of eight early exits remains unknown.
