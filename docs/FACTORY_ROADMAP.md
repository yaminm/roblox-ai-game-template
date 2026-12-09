# Factory roadmap

This roadmap advances two tracks in parallel:

- **Game track:** ship and improve real games such as Parcel Post.
- **Factory track:** remove repeated friction and expand safe autonomy using evidence
  from those games.

Do not pause a useful game merely to perfect the factory, and do not hide factory
learning inside one-off game work.

## Maturity model

| Level | Meaning | Current evidence |
| --- | --- | --- |
| F0 — Assisted | Human directs nearly every step. | Surpassed for implementation. |
| F1 — Autonomous task | Agent completes a bounded task through tests/PR. | Proven. |
| F2 — Autonomous milestone | Approved GAME.md milestone proceeds through implementation, verification, Studio evidence, PR and CI with only real gates. | Proven by Picture Parcel and Parcel Post M1; M2/M3 have deferred live-persistence acceptance. |
| F3 — Coordinated game program | Multiple independent work cells/reviewers can run a game roadmap with durable handoffs and low human coordination. | Not yet proven. |
| F4 — Autonomous game lifecycle | Research → design → build → private/public launch → analytics → iteration operates as one measured loop. | Not yet built. |
| F5 — Portfolio factory | Several games progress concurrently under budgets, priorities and shared learning without human becoming the scheduler. | Long-term target. |

The engineering line is around F2. The overall factory is lower because market
research, assets, launch analytics, independent agent review, and portfolio scheduling
are not yet autonomous.

## Current foundation

Already proven:

- reviewed/versioned game template and provenance;
- exact Approved GAME.md planning → creation handoff;
- server-authoritative implementation patterns;
- canonical verification and CI;
- real Studio MCP gameplay acceptance;
- representative desktop/mobile-touch acceptance;
- deterministic persistence/failure testing;
- real two-client multiplayer/RemoteEvent isolation using Studio test tooling;
- explicit human gates and truthful pending-evidence reporting;
- intervention/friction classification in game evidence.

Known debt:

- Parcel Post live Roblox DataStore save/rejoin acceptance still needs closure;
- current workflows depend on a human conversation to select the next milestone/gate;
- no factory-wide intervention/assumption telemetry;
- no independent reviewer cell;
- no asset-production lane;
- no market research/opportunity scoring loop;
- no launch/analytics/experiment loop;
- no multi-game scheduler or durable cross-agent handoff protocol;
- no cost accounting per accepted milestone/game;
- stale documentation has already occurred after a release, proving doc drift is a
  real factory risk.

## Phase A — Instrument the single-game loop

Do this while Parcel Post continues.

1. Add a lightweight machine-readable factory run summary to future milestones:
   human interventions, assumptions, blockers, lead time, retries/rework, evidence,
   and reusable-improvement candidates.
2. Establish an assumption log: reversible assumptions can proceed; consequential
   assumptions escalate with risk and impact.
3. Record milestone start/end and blocked time so idle/waiting becomes measurable.
4. Add one independent review pass on meaningful gameplay milestones before human
   review; measure findings and false-positive/rework cost.
5. Finish Parcel Post's deferred live DataStore acceptance rather than replacing it
   with more simulated infrastructure.
6. Move Parcel Post from systems-readiness into player-value milestones: onboarding,
   observed fun, content/progression, and analytics instrumentation.

Exit signal: five consecutive milestones have complete factory metrics and no repeated
avoidable human intervention without a documented factory response.

## Phase B — Autonomous single-game supervisor

Build only after Phase A shows where coordination time is actually spent.

A supervisor owns one approved game roadmap and:

- chooses the next ready milestone/task;
- keeps workers from stopping after an obvious safe next step;
- creates durable GitHub handoffs when context/session changes;
- tracks assumptions and human-gate questions;
- invokes implementation and independent review/QA cells;
- repairs CI/test failures within scope;
- reports one concise decision/gate queue to the human.

Use GitHub issues/PRs as the first coordination substrate before inventing a new
message bus or control-plane service.

Exit signal: a multi-milestone game iteration proceeds from approved roadmap to
review-ready changes with the human acting mainly on product/risk gates.

## Phase C — Full game-production cells

Add cells when the game needs them:

- market/research and opportunity scoring;
- game/economy design;
- implementation;
- UI/3D/asset generation;
- independent code review;
- QA, abuse/security and performance;
- release operations;
- analytics and experiment analysis.

Each cell needs explicit inputs, outputs, acceptance, authority and cost. Prefer
parallelism where work is genuinely independent; avoid role theater.

Exit signal: one real game reaches a controlled external playtest through a mostly
agent-operated lifecycle and returns actionable player data.

## Phase D — Analytics-driven improvement

For released/private-alpha games:

- instrument onboarding and core progression funnels;
- track D1/D7/D30 retention, average session/playtime, acquisition/play-through rate;
- add monetization metrics only when monetization actually exists;
- compare to Roblox benchmarks when sample size and dashboard support make comparison
  meaningful;
- generate hypotheses from data, implement bounded experiments, and measure impact.

Product metrics must outrank engineering throughput.

Exit signal: the factory can detect a product problem, propose a bounded change,
ship it under gates, and evaluate whether player outcomes improved.

## Phase E — Multi-game portfolio factory

Only after a single-game supervisor is reliable:

- maintain an opportunity/game portfolio with explicit budgets;
- run multiple game programs concurrently;
- schedule agent capacity based on expected value and cost, not agent availability;
- isolate branches/worktrees/accounts and detect conflicting work;
- maintain fresh-context handoffs and recovery from interrupted workers;
- measure cross-game reuse and stop maintaining "shared" capabilities with one consumer;
- add a factory-improvement/waste observer that proposes changes from metrics.

Fixed shifts, heartbeats, model tiering, and a dedicated orchestration service become
implementation options here, not assumptions today.

## Next concrete work

### Parcel Post

1. Complete live DataStore/API acceptance now that an isolated experience exists.
2. Close/merge M2 and stacked M3 when their deferred evidence passes.
3. Define the next **player-value** milestone rather than another synthetic systems test:
   observed onboarding/fun, progression content, or a small social/replay hook.
4. Add analytics instrumentation before the first meaningful external cohort.
5. Start measuring product outcomes, not only engineering acceptance.

### Factory

1. Land the factory vision, roadmap and metrics contract.
2. Add factory-run/intervention telemetry v0 to one future Parcel Post milestone.
3. Trial a separate reviewer agent on a real Parcel Post PR; compare its useful findings
   to review cost.
4. Create the first market/opportunity research brief only when choosing the game after
   Parcel Post or when Parcel Post's product direction genuinely needs market evidence.
5. Revisit a supervisor/orchestrator only after telemetry shows human scheduling or
   idle waiting is a repeated bottleneck.
