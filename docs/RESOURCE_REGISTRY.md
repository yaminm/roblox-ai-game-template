# Software Factory — resource registry

This is the intake queue for external inspiration across all factories, provisionally
maintained here alongside [shared principles](SOFTWARE_FACTORY_PRINCIPLES.md).
It is not a second set of rules. Reviewed principles and their rationale live in the
relevant versioned contract; internal product observations live in
[CROSS_PRODUCT_LEARNINGS.md](CROSS_PRODUCT_LEARNINGS.md) or game evidence.
A link being registered does not imply its claims have been verified or adopted.

## Intake and review

When the user shares a factory resource, register it immediately (even if inaccessible)
in the existing factory repository, deduplicating by original URL. Preserve source
identity, distinguish supplied text from independently retrieved text, and explicitly
mark unavailable material. Do not invent findings. If the resource is relevant,
compare it against the existing contracts and record the smallest useful next decision.
No new tooling or agent role merely to process a link.

Status: **captured** (not yet reviewed), **candidate** (proposed adaptation),
**documented** (rule exists in repository; adoption/propagation may be pending),
**validated** (specific evidence exists), **rejected** (reason recorded).
Record access separately from status. Promote a candidate by a reviewed PR with
rationale, scope, verification criteria and evidence; do not label a proposed rule
as enforced. Keep one row per resource, with stable IDs and links to decisions/PRs.
When a new source adds no value, record why rather than duplicate rules.

## Registry

| ID / source | Scope | Access / status | Existing coverage, gap and next decision |
| --- | --- | --- | --- |
| SF-001 — Michał Prządka, [I Am a Factory Worker Now](https://www.michalprzadka.com/blog/factory-worker) | Shared / games | Previously documented; documented | [Factory vision](FACTORY_VISION.md#source-inspiration-and-adaptation) and [PR #3](https://github.com/yaminm/roblox-ai-game-template/pull/3): durable handoffs, autonomous continuation, independent verification, measure waste; intentionally defer fixed shifts and large orchestration. Evaluate with milestone data. |
| SF-002 — Addy Osmani, [Shift Left with AI agents](https://lnkd.in/p/eyuj2Eg4) | Shared | Previously documented; documented | [Continuous Shift-Left Improvement](SOFTWARE_FACTORY_PRINCIPLES.md#continuous-shift-left-improvement); [PR #3](https://github.com/yaminm/roblox-ai-game-template/pull/3). Evaluate prevention at earliest practical point, prefer deterministic controls, reproduce defect; enforcement and cross-product adoption are not established by documentation alone. |
| SF-003 — Anthropic, [Claude Code best practices](https://code.claude.com/docs/en/best-practices) | Shared | User supplied introduction; captured | Existing verification, scoped contracts and review overlap with supplied introduction. Review full article before claiming any further gap; compare guidance against AGENTS.md and CODEX_WORKFLOW.md. |
| SF-004 — Sean-Michael Lewis, Dropbox.Tech, “How Dash uses context engineering for smarter AI” (2025-11-17) | Shared | User supplied excerpt; captured | Relevant to retrieval, filtering and delivering task-specific context to agents. Review full article and resolve original URL before proposing changes; compare with current repository contracts and selective skill loading. |
| SF-005 — Boris Cherny, [X post](https://x.com/bcherny/status/2135821781680509089) | Shared | Link only in available record; captured | Recover original content before gap analysis; do not infer advice from author identity. |
| SF-006 — Addy Osmani, [X post on game testing](https://x.com/addyosmani/status/2132737146096353512) | Games | Link and conversation topic; captured | Recover full post; compare against [TESTING.md](TESTING.md), real runtime and device acceptance, and regression evidence. |
| GF-001 — Aiazujeta, [20 Video Game Design Principles for Creating Impossible-to-Ignore Experiences](https://x.com/Aiazujeta/status/2138135417413054674) | Game Factory / Roblox / mobile / web games | User supplied introduction only; candidate | Introduction advocates progression, rewards, challenge and discovery without frustration or dependency. Original list of 20 was not supplied; see our own proposed design review below, not a transcription. |
| SF-007 — Alex Prompter, [X post](https://x.com/alex_prompter/status/2138224887424802987) | TBD | Link only; captured | Post inaccessible in conversation. Obtain original text/image; classify, compare, and decide whether adaptation is worthwhile. No findings attributed yet. |

## GF-001: proposed game-design review (internal adaptation, not source transcription)

Existing GAME.md already requires audience, player fantasy, first-minute experience,
core loop, device/input, runtime scenarios and a human fun hypothesis. The roadmap
already calls for player-value milestones and analytics. Do not replace these or
require a new service, agent or universal score.

Candidate checklist for **new or materially changed gameplay**, adapted to genre,
audience and milestone: core loop, onboarding, clear goals, immediate feedback,
progression, meaningful rewards, challenge/flow, skill mastery, agency, curiosity,
discovery, variety, meaningful choices, risk/reward, game feel, emotional engagement,
social play where appropriate, replayability, fairness, and ethical retention.
These are our proposed review lenses, not the unavailable original twenty principles.

Trial a lightweight **Fun Gate** in the next appropriate player-value milestone:
- Before implementation, describe the core action, intended first meaningful experience,
  expected learning/challenge curve and one observable playtest hypothesis in GAME.md.
- Prototype and test the loop before investing in breadth. Separate technical runtime
  acceptance (input, state, feedback, errors and device fit) from human observations
  (comprehension, delight, frustration, voluntary replay).
- Agree on context-specific success criteria; a first enjoyable action within 30 seconds
  is only an example hypothesis, not a universal threshold. Observe first action/time,
  unaided onboarding, repeat attempts, perceived fairness and reasons players stop.
- Avoid manipulative incentives, coercive streaks, punitive absence, pressure to spend,
  or optimizing retention alone, especially for younger players. Make stopping easy.
- Record participant count, build/revision, device, tasks, observed behavior, uncertainty,
  decision and follow-up. Never fabricate players, observations or an agent's fun score.
  Missing human evidence remains pending, not a technical failure or a claimed fun pass.

Next decision: trial on a real eligible Parcel Post onboarding/progression milestone
or a mobile game prototype, compare review effort and observed gaps, then consider
adding a small reusable checklist to the planning skill/GAME.md. No existing release
or product contract changes as a result of registration alone.

## Initial learning record

2026-12-30 — The user repeatedly supplied factory resources and asked where the
learning was written. Some sources were already embedded in principles and PR #3,
but later links were only discussed in chat, and inaccessible sources had no durable
queue. Impact: repeated user follow-up and risk of losing useful references.
Control: this lightweight registry attached to the existing principles; no new repo.
Verification: the next source has a durable record even when unreadable, and adopted
rules link back to their actual evidence rather than duplicating source summaries.
Status: proposed through this documentation PR; future reuse and propagation pending.
