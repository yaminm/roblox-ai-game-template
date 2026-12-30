# Autonomous Roblox Game Factory

## Product thesis

The product is not a single Roblox game. The product is a reusable, increasingly
autonomous system that discovers, designs, builds, validates, launches, measures,
and improves Roblox games.

Games are both products and production evidence. A game must be worth building for
players, while every real delivery cycle teaches the factory where autonomy, quality,
cost, coordination, or tooling still break down.

The current factory foundation consists of:

- `roblox-ai-game-template`: the reusable game-development line and repository contract;
- `roblox-ai-game-plan` and `roblox-ai-game-create`: product planning and creation skills;
- `roblox-ai-template-validation`: the reusable-harness validation lab;
- real game repositories such as Parcel Post: products and dogfood for the factory.

Until executable cross-game orchestration exists, this repository is the canonical
home for the factory's operating principles. Do not create a separate control-plane
service or repository merely to represent an architecture diagram.

## Long-term capability

The factory should eventually be able to operate the full game lifecycle with humans
focused on priorities, judgment, and risky gates:

1. research the Roblox market and identify opportunities;
2. design game concepts, loops, progression, economy, and measurable hypotheses;
3. turn approved product intent into milestones and tasks;
4. implement code, UI, world content, and assets;
5. perform independent code, security, performance, and game-quality review;
6. run repository, Studio, device, multiplayer, persistence, and abuse acceptance;
7. launch under explicit risk gates;
8. collect product and operational data and improve existing games;
9. run multiple games concurrently without coordination collapse;
10. improve the factory itself from observed friction, failures, and repeated human work.

This is a direction, not permission to pre-build every layer now.

## Shared software factory principles

Apply [SOFTWARE_FACTORY_PRINCIPLES.md](SOFTWARE_FACTORY_PRINCIPLES.md) across products, with game-specific rules below. [CROSS_PRODUCT_LEARNINGS.md](CROSS_PRODUCT_LEARNINGS.md) records initial evidence and proposed reusable controls. Product-specific and human gates remain binding.

## Operating principles

### 1. Human intervention is production data

Every human clarification, manual recovery, permission request, and correction is
classified. Repeated or expensive interventions should produce a reusable process,
instruction, test, or tool improvement. Necessary product decisions and risk gates
are not failures of autonomy.

### 2. Failures should strengthen the line

A defect or operational failure should first be fixed in the affected game. Then ask
whether the failure class is likely to recur. Promote a reusable control only when the
evidence justifies it; do not turn one incident into a generic framework automatically.

### 3. Reuse is a hypothesis until a second consumer exists

Game-specific capabilities should be designed with clean boundaries, but they remain
game-owned until reuse is demonstrated. Prefer extracting a capability after repeated
need over building a shared platform "just in case."

### 4. Agents default to progress inside approved scope

When the next action is safe, reversible, and already covered by the approved product
contract, the agent should decide and continue rather than stop to offer the next step.

If a consequential detail is unknown, use the assumption escape hatch:

- record the assumption and why it is safe enough to proceed;
- continue when it is reversible and does not cross a human gate;
- escalate immediately when a wrong assumption risks product direction, production
  state, money, secrets, destructive changes, or an irreversible external action.

### 5. Quality and player outcomes outrank activity

PR count, commit count, lines of code, agent count, and token volume are operational
signals, not success metrics. The factory is judged by player value, quality, lead time,
cost, human attention, retention, revenue when relevant, and the rate at which the same
problem stops recurring.

### 6. Complexity must earn its keep

Before adding orchestration, abstractions, guards, services, or process steps, ask:

- Did this problem actually occur?
- How often does it occur?
- What is the cheapest control that handles the common case?
- Can the game continue safely without solving the long tail now?

Prefer a simple rule that works reliably for most cases over machinery that optimizes
rare hypothetical failures.

### 7. Separate game delivery from factory mutation

A game milestone should normally finish under the rules it started with. Record factory
improvement candidates during the run and apply them separately unless the milestone is
blocked by a genuine reusable defect. This limits moving-goalpost failures and makes
before/after evidence meaningful.

### 8. Independent verification matters more as autonomy rises

The author of a change should not be the only source of confidence. Repository gates,
Studio acceptance, runtime evidence, CI, and eventually independent reviewer agents
provide separation between production and verification. Never replace missing evidence
with confidence or self-report.

## Minimal factory architecture

The long-term architecture has five logical layers. Only build a layer when real work
requires it.

### Portfolio/control plane

Chooses what games and factory improvements deserve work, manages budgets and risk
gates, and tracks portfolio outcomes. Today this role is mostly human.

### Game program layer

Owns a game's `GAME.md`, milestones, durable decisions, assumptions, handoffs, and
release state. A future game supervisor may coordinate several work cells.

### Work cells

Specialized agents for planning/design, implementation, assets, review, QA/security/
performance, launch, and analytics. Today planning and implementation are the most
mature cells; do not create role agents without useful parallel work for them.

### Reusable factory platform

Template, skills, verification, CI, Studio MCP practices, security rules, release
provenance, and only those cross-game capabilities that have earned reuse.

### Observation and learning plane

Captures interventions, assumptions, failures, cycle time, cost, quality, product
outcomes, and factory-improvement candidates. This is the next important missing layer.

## Human role and gates

Humans retain:

- portfolio priorities and capital/budget limits;
- approval of unsettled product direction;
- decisions where goals conflict or evidence is insufficient;
- secrets and privileged credentials;
- destructive operations;
- public/paid asset publication;
- production data or schema mutations;
- public release and other high-impact external actions unless a narrower standing
  authorization has explicitly been created.

The target is not "zero humans." The target is to spend human attention only where
judgment, risk ownership, or product taste actually adds value.

## Source inspiration and adaptation

This operating model is informed by Michał Prządka's "I Am a Factory Worker Now"
(https://www.michalprzadka.com/blog/factory-worker): keep agents from idling,
use durable coordination and handoffs, record assumptions, separate risky gates,
add independent review, measure waste, and push back on agent over-engineering.

We deliberately do **not** copy mechanisms such as fixed ten-hour shifts, hundreds of
agents, or a large management hierarchy before our workload demonstrates the need.
The factory should grow from observed Roblox game-production bottlenecks.
