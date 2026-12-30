# Agent contract

[Software Factory](docs/software-factory/README.md) — shared principles, resources, domain guides and milestone evidence.

Before editing, read [GAME.md](GAME.md), [factory vision](docs/FACTORY_VISION.md),
[shared software factory principles](docs/SOFTWARE_FACTORY_PRINCIPLES.md),
[architecture](docs/ARCHITECTURE.md), [ownership](docs/OWNERSHIP.md),
[testing](docs/TESTING.md), and [security](docs/SECURITY.md). Inspect Git status,
the current branch, and recent history; preserve unrelated work. Resolve acceptance
criteria from GAME.md and the user's task before implementing a milestone.

## Factory operating behavior

This repository is part of an autonomous Roblox game factory. The game is the product;
the repository and agents are the production system.

Inside already-approved scope, default to deciding and continuing. Do not stop merely
to offer an obvious next step. If a missing detail is reversible and low-risk, record
the assumption and proceed. Escalate when a wrong assumption could change product
direction, cross an explicit human gate, mutate production/public state, expose
secrets, spend money, cause destructive changes, or create material irreversible risk.

Treat every human intervention, blocker, and failure as production data. At the end of
a milestone classify material interventions and record any factory-learning candidate.
Do not turn one game-specific incident into shared infrastructure automatically:
prefer extraction after repeated evidence or a clearly high-leverage reusable defect.
Before adding machinery, ask whether the problem actually occurred and whether a
simpler rule handles the common case.

Keep game delivery and factory mutation separate when possible. Finish a milestone
under the rules it started with; capture reusable follow-up work instead of expanding
scope mid-task. Success is player/product quality, lead time, cost, trustworthy
evidence, and reduced avoidable human attention—not PR count or lines of code.
See [FACTORY_METRICS.md](docs/FACTORY_METRICS.md).

Make the smallest coherent change in strict Luau. Git is authoritative for
source and configuration: edit Rojo-owned source on disk, never permanently
through Studio MCP. Keep trusted state server-owned; validate client intent.
Add/update tests with behavior changes. Keep the baseline dependency-free;
avoid unrelated refactors and require approval for dependencies/frameworks.

Before completion:
1. Run `./scripts/verify.sh` and resolve failures.
2. Inspect the full diff and self-review correctness, scope, security, tests,
   source ownership, and accidental changes.
3. For gameplay, UI, physics, replication, hierarchy, remotes, character, or
   other runtime changes, perform the actual Studio MCP playtest in
   [TESTING.md](docs/TESTING.md), including GAME.md's required device/input profiles.
   A build is not runtime evidence. If Studio is
   unavailable, report runtime validation pending and do not claim completion.
4. Follow [CODEX_WORKFLOW.md](docs/CODEX_WORKFLOW.md): commit coherent verified
   work on the intended task branch, push, create/update its PR, and inspect CI.
   Report commands/results, runtime observations, commit/PR, remaining limits,
   material assumptions, interventions, and factory learnings.

Merging, production publishing/deployment, modifying secrets, production data
mutations, public/paid asset uploads, and destructive Git operations require
explicit human approval. Never merge by default. Repository bootstrap may reuse
existing local credentials through its private credential writer; never reveal
credentials or commit them.

For first-time setup use [NEW_GAME.md](docs/NEW_GAME.md); for Studio connection
use [MCP_SETUP.md](docs/MCP_SETUP.md); for harness upgrades use
[HARNESS_UPGRADES.md](docs/HARNESS_UPGRADES.md). These instructions apply to Codex,
Claude, Cursor, and other coding agents. Product intent lives in GAME.md. Factory
direction lives in FACTORY_VISION.md; neither silently overrides the other.
