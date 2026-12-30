# Factory metrics

The factory is successful when it produces better games faster, cheaper, and with less
unnecessary human attention while preserving trustworthy quality. Activity metrics such
as commits, PRs, lines of code, number of agents, or tokens consumed are not goals.

## Measurement rules

1. Measure **accepted player/product value**, not raw production.
2. Separate required human judgment/gates from avoidable intervention.
3. Separate blocked time caused by external systems from agent idle time.
4. Never count simulated evidence as live evidence.
5. Establish baselines before optimizing a metric; avoid gaming a target.
6. A factory improvement is successful only if it reduces recurrence/cost without
   degrading game outcomes or quality.

## Autonomy

### Human interventions per milestone

Count and classify every intervention:

- product decision;
- permission/risk gate;
- environment/external blocker;
- game-specific clarification;
- missing repository instruction;
- missing skill/factory instruction;
- tooling limitation;
- correction of agent error.

Track total and **avoidable** interventions separately.

### Human attention minutes

Approximate minutes of active human work needed to move a milestone from approved to
review-ready. This is more meaningful than message count.

### Autonomous continuation rate

`safe next steps completed without asking / safe next steps available`

A low value indicates agents are stopping to ask "should I continue?" despite already
having scope and authority.

### Assumption quality

Track assumptions made without blocking:

- accepted unchanged;
- corrected later with low cost;
- corrected later with high rework/risk.

The goal is not zero assumptions; it is safe, explicit decision-making.

### Gate precision

For each escalation, ask whether a human gate was genuinely required by product/risk
policy. Repeated false escalations are factory defects; bypassed genuine gates are
more serious defects.

## Flow and efficiency

Track per milestone/game:

- idea → approved GAME.md lead time;
- approved milestone → first playable time;
- approved milestone → review-ready time;
- blocked time and blocker category;
- agent idle/waiting time when observable;
- number of retry/rework loops;
- verification/runtime test duration;
- model/token/compute cost where available;
- cost per accepted milestone and later per successful experiment.

PR throughput may be recorded for diagnostics but is not a north-star metric.

## Quality and safety

- canonical verification pass rate;
- first-pass CI rate;
- first-pass Studio acceptance rate;
- regression/escaped-defect rate;
- revert rate after merge;
- number/severity of security/authority defects;
- false-positive review findings and review-induced churn;
- percentage of required runtime evidence actually completed;
- production/public incidents.

Truthful "pending" evidence scores better than a fabricated pass.

## Player/product outcomes

As games reach external cohorts, measure Roblox product outcomes first:

- time to first successful/fun action;
- onboarding funnel completion;
- D1, D7 and D30 retention;
- average session/playtime;
- repeat-session frequency;
- acquisition/play-through conversion;
- social/replay behavior relevant to the game;
- qualitative observed confusion and delight.

When monetization exists, add:

- payer conversion;
- revenue;
- ARPDAU/ARPU where available;
- ARPPU;
- revenue per new-user cohort.

Roblox's analytics guidance explicitly centers D1 and session time for early engagement,
D7/D30 for longer-term progression, and payer conversion/ARPPU/revenue once monetized:
https://create.roblox.com/docs/production/analytics

Do not optimize monetization metrics before the game has a deliberate monetization
design and appropriate player safeguards.

## Learning and reuse

### Repeat-intervention rate

How often the same avoidable human intervention recurs after the factory has seen it.

A strong rule: after the second materially similar avoidable intervention, create a
factory-improvement candidate or document why automation is not worth it.

### Reusable capability adoption

For each extracted shared capability:

- number of real game consumers;
- integration effort per consumer;
- defects caused by reuse;
- maintenance cost;
- measured time/intervention saved.

A capability with one consumer remains suspect as shared infrastructure.

### Factory-change ROI

Before/after comparison of the metric the change intended to improve. Remove or simplify
factory machinery that costs more than the recurring problem it solves.

### Documentation freshness

Track contradictory/stale instructions found by agents and time since release-changing
facts were reflected in docs. Doc drift is a production defect because agents treat
repository instructions as authoritative.

## Parallelism and coordination

When multiple work cells/games exist, add:

- active games per human attention hour;
- merge/rebase/worktree collision rate;
- duplicate work rate;
- blocked-agent ratio;
- handoff recovery success after context/session replacement;
- time from agent completion to next useful assignment;
- coordinator cost relative to delivered player value.

Do not optimize for maximum simultaneous agents. Scale parallelism only while product
throughput and quality improve.

## Initial baseline for the next five milestones

For the next five meaningful game milestones, collect data before setting aggressive
numeric targets.

Required:

- 100% of human interventions classified;
- 100% of assumptions that affect implementation recorded;
- 100% of missing acceptance evidence reported as pending rather than passed;
- milestone start/end and blocked time recorded;
- at least one factory-learning summary per milestone, even when the answer is
  "no reusable change justified";
- no repeated avoidable intervention ignored after its second occurrence.

After five milestones, set targets from actual distributions rather than guesses.
