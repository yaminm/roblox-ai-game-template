# Milestone record

Copy the relevant fields into the product handoff. Link existing evidence once. Use unknown for missing measurements. [Factory index](README.md) · [Metrics](../FACTORY_METRICS.md)

| Field | Entry |
| --- | --- |
| Product, milestone, revision and environment | |
| User journey and observable acceptance condition | |
| Assumptions and deferred scope with re-entry condition | |
| Start, finish, external blocking intervals and human minutes | |
| Interventions by category, avoidable subset and cause | |
| Earliest failure check, reproduction and passing result | |
| Automated evidence and gaps | |
| Device and human observations or pending | |
| Release state, verified revision and rollback | |
| Local fix or shared candidate, rationale and next owner | |

Compare similar milestones using elapsed time minus the union of external blocking intervals. Report total elapsed time alongside it. Count each intervention once and tag avoidable ones separately. Track repeat defects and accepted journeys alongside effort. Establish a baseline before setting targets.

## Example decision (illustrative)

A narrow screen passes the page overflow test but leaves the comparison form unusably thin. Add an assertion on the form width and a real interaction at the failing breakpoint. Keep it local until another product shows the same failure class or the risk justifies broader coverage. A passing browser test leaves physical-device acceptance pending.
