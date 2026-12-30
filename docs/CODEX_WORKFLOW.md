# Task branches, review, and delivery

For a new game without a product contract, use the optional
[planning skill](../skills/roblox-ai-game-plan/SKILL.md), then the
[creation skill](../skills/roblox-ai-game-create/SKILL.md). Installation and the
starting workspace are described in the [README](../README.md#optional-codex-skills).
The Git-tracked skill files are authoritative; installed copies are local tools.
Review changes before updating installed copies; the skill installer refuses to
overwrite existing skill directories. An approved GAME.md milestone needs no new
brainstorming. After each major iteration, summarize changes, results, and remaining
work in the conversation; keep durable product intent in GAME.md.

Planning approval identifies one canonical GAME.md. Approval plus a request to proceed
continues directly to creation with the exact artifact. In a new conversation without
a repository, supply its approved path/content; existing repository GAME.md and agent
instructions take precedence over installed skill defaults. Installing v1.1.0 skills
does not automatically upgrade a v1.0.0 game.

Before the first session, select a model supported by the actual Codex account.
An unsupported-model startup error occurs before skills can run; use the account's
model picker or a per-session CLI model selection as described in the
[official Codex configuration guide](https://learn.chatgpt.com/docs/config-file/config-basic).
Keep personal model/authentication settings outside the repository; do not silently
switch accounts or rewrite global configuration to repair a game task.

## Human-driven mode

The user writes a milestone in GAME.md, opens `codex` in the repo, and requests
that milestone. AGENTS.md supplies implementation/verification requirements.
Use the intended task branch; if starting on `main`, create `codex/<task>` before
editing. Preserve unrelated local work and inspect any existing task PR first.

Implement → canonical gate → required Studio smoke/game/device acceptance → diff and
self-review → coherent commit → push → create/update one task PR → inspect CI →
human review/merge. This project expects a PR for a completed normal task unless
the user requests local-only work. Never merge by default.

Derive required device/input profiles from GAME.md using TESTING.md. Record actual
input evidence separately from visual layout checks and pending tooling limitations.

Self-review the entire task diff against acceptance criteria, authority/input
validation, module boundaries, tests, ownership, whitespace, and accidental
files/secrets. Fix issues and repeat affected checks. Use `git diff --stat` and
`git diff <base>...HEAD` plus staged/unstaged diffs; inspect files themselves.

Commit only completed task files. Confirm the intended GitHub account before
push/PR operations (`gh api user --jq .login` or the connected GitHub account).
Do not substitute a work/personal identity without authorization. Push normally,
then `gh pr create` or `gh pr edit` the existing task PR; inspect its actual CI
run/checks and repair failures. A queued or running check is not a passed check.

## Autonomous assignment mode

Given scope and acceptance criteria, Codex can implement, test, run Studio MCP,
self-review, commit/push, update the task PR, and repair CI without repeated
setup instructions. Inside approved scope, default to deciding and continuing rather
than pausing to offer an obvious next step. Ask only for missing product intent,
conflicting requirements, or actions outside the assignment/human gates.

When a reversible low-risk detail is missing, record the assumption and proceed.
Escalate a consequential assumption with the concrete risk of being wrong. Durable
handoffs should live in repository/GitHub state rather than relying on conversational
memory. Both modes retain AGENTS.md's human approval gates for dependencies,
secrets, destructive operations, publication, production data, and merging.

If tools/authentication/Studio are unavailable, complete independent work and
report the specific blocker and unverified behavior. Do not invent verification.
PR descriptions report concrete behavior, commands/results, actual runtime
observations, and limits rather than session transcripts.

## Factory feedback loop

A completed milestone produces two outputs:

1. the game change and its acceptance evidence;
2. a short factory-learning record.

Classify material human interventions, blockers, assumptions, and corrections using
[FACTORY_METRICS.md](FACTORY_METRICS.md). Identify whether any friction is a
game-specific issue, environment/tool limitation, missing repository/skill instruction,
or reusable factory defect.

Do not automatically modify the harness from a game task. Record a factory-improvement
candidate when the issue is repeated, expensive, or clearly cross-game. Prefer a
separate factory PR so the game milestone can finish under stable rules. If no reusable
change is justified, say so explicitly.

When a worker/session must stop, leave a durable handoff with current goal, completed
evidence, exact branch/head, blockers/gates, assumptions, and next safe action. The
long-term factory may automate heartbeats/shifts, but GitHub/repository state is the
coordination substrate until measured scale requires more machinery.
