# Software Factory — shared operating principles
Version: 0.3 | 2026-12-30 | Proposed for adoption

These rules apply to consumer websites, games, internal tools and future products. The factory is the reusable learning and delivery system; each product must still deliver real value in its own right. Product-specific contracts and explicit human safety gates remain authoritative. Do not introduce a new platform solely to enforce this document.

## 1. Product value and scope
- Start with the user's job, desired outcome, and a concrete acceptance scenario. Ask what a capability adds over the simpler alternative before investing.
- Finish one meaningful end-to-end journey before expanding breadth. Prioritize by user impact, risk, and evidence, not feature count or agent activity.
- Separate implemented, tested, user-validated, and released. A prototype or technically passing feature is not automatically ready for public use.
- Defer unproven capabilities in a backlog with a reason, owner or next decision, and measurable re-entry criteria. Hide/disable public entry points and direct routes when necessary; preserve code and tests. Do not advertise hidden capabilities. Do not confuse a feature flag with a security boundary.
- For each recommendation or metric, distinguish known facts from estimates, assumptions, and missing data. Never fabricate certainty, savings, reviews, customer counts or agent activity.

## 2. Design and experience
- Design around the user's next action: put the main value/result first, optional settings later; place help and acquisition links at the point of friction.
- Keep the whole journey coherent. A shared design system is more than colors: grid, alignment, hierarchy, spacing, typography, states, navigation and interaction behavior. Reuse approved components and tokens.
- Every heading, card, illustration, icon, CTA and disclosure must earn its space. Remove repeated copy, nested frames, decorative dashboards, unexplained actions and artificial whitespace. Preserve authentic product identity and human-approved taste; do not mistake generic polish for usability.
- Make mobile a first-class design constraint. Test narrow screens, touch targets, readable fields, currency/number wrapping, RTL where applicable, and navigation/scroll stability. No horizontal overflow alone does not prove a usable layout.
- Include empty, loading, invalid, partial-data, recovery, and success states. Do not hide the controls needed to fix an error. Provide a clear alternative when the preferred workflow is unavailable.
- Inspect actual rendered screens and real interactions before declaring visual quality. Test the highest-value complete journey on representative devices; label emulation separately from real-device evidence. Use an independent reviewer where available; never claim a separate agent ran if it did not.

## 3. Quality, evidence and release
- Define acceptance before implementation. Use risk-based unit, integration, end-to-end, security, accessibility, and runtime checks; add regressions for the failure class, not only its screenshot or symptom.
- Synthetic fixtures establish deterministic behavior. Real representative data, production-like environments, and actual runtime/device tests establish compatibility. Never silently equate them.
- Verify layout geometry and user-visible state, not just element presence. Keep screenshots with the tested commit and viewport. Human review of screenshots is distinct from screenshot generation.
- Use one coherent commit/change set where practical. Inspect diffs, preserve unrelated work, run relevant checks, verify the exact commit and environment. A green CI, preview deployment, merge, and verified production release are four distinct states.
- Do not weaken a failing test merely to obtain green CI. Diagnose whether the product, test, or environment is wrong; record justified changes to tolerances.
- Keep privacy, source provenance, current external facts, permissions and explicit human release/budget/destructive-operation gates intact. Do not bypass quotas or safeguards. Report pending evidence and blockers plainly.
- Use the lightest process appropriate to risk. Reversible safe changes within approved scope can proceed with documented assumptions; escalate consequential unknowns. No unnecessary confirmation loops, unrequested spending, or pretending to perform background work.

## 4. Learning loop (mandatory at meaningful milestone close)
1. Record the material human correction, escaped defect, friction, failed assumption, or blocker with evidence and impact.
2. Fix the affected product first; identify the underlying failure class and distinguish product-specific from reusable learning.
3. Pick the smallest durable response: regression check, acceptance checklist, agent instruction, runbook, reusable component, skill, or documented decision. After a second materially similar avoidable intervention, create a factory-improvement candidate or explain why a control is not worth it.
4. Give the candidate an owner or next decision, a status, and verification criteria. Keep delivery and factory mutations separate unless a shared defect genuinely blocks delivery.
5. Evaluate whether the new control works on subsequent tasks. Prefer measured reuse after a second consumer; retire controls that cost more than the problem. Do not build generic machinery prematurely.

Minimal learning record: date; product/milestone; observation/evidence; impact; root cause or hypothesis; product fix; reusable control; validation; status/next decision. No personal data, secrets or raw customer documents.

### Continuous Shift-Left Improvement

A defect, failed validation, or avoidable human intervention is an opportunity to improve the production system, not just the product. Evaluation of prevention is mandatory for material failures; adding a new control is not automatically mandatory.

- Identify the root cause or failure class and fix the affected product.
- Identify the earliest reliable, practical point at which the failure could have been prevented or detected. Prefer designs and type-level constraints, static analysis/lint, and deterministic checks over prompt-only instructions where they provide equivalent protection. Use targeted tests, integration/runtime/device acceptance, and human judgment where earlier checks cannot establish the required behavior. Consider formal modeling for high-risk concurrency or state-machine invariants when justified.
- Choose the smallest effective control, accounting for recurrence risk, impact, maintenance cost, false positives, and available evidence. If a new control is not justified, record why; do not add machinery merely to satisfy this principle.
- For a new executable control, demonstrate that it catches the original defect (or a representative reproduction of its failure class) and passes after the fix. If this cannot be demonstrated, record the verification gap; do not claim prevention is proven.
- Assign the control to the narrowest appropriate layer: product, domain-specific factory (e.g., Roblox Factory), or shared Software Factory. Promote reusable controls based on evidence or clearly high leverage, preserving the stable delivery workflow and existing human gates.
- Replace redundant agent guidance with verified deterministic enforcement when equivalent coverage is established. Retain essential intent, exceptions, safety gates, and runtime acceptance that cannot be enforced by the earlier control.

Record the prevention decision and verification in the learning record. Measure fewer repeat defects and avoidable human interventions at equal or better product quality, not the number of controls added.

Source inspiration: Addy Osmani, Shift Left with AI agents (https://lnkd.in/p/eyuj2Eg4).

## 5. Measures of success
Track user outcome (successful journey, comprehension, time to value, retention where relevant), escaped defects, actual acceptance evidence, rework, lead time, cost and avoidable human interventions. Distinguish human product judgment/risk approvals from preventable corrections. Count repeat interventions after a control is introduced. PRs, tokens, agents and lines of code are diagnostic signals, not goals.

## 6. Adoption

### Resource intake

Capture every user-shared factory resource in the [resource registry](RESOURCE_REGISTRY.md)
when received, even if the source is inaccessible. Record the access limitation,
scope, status and next decision; deduplicate by source URL. Intake does not constitute
adoption. Keep adopted rules and rationale in the reviewed contract, and link to them
from the registry rather than duplicating them. Until this change is adopted across
products, this repository remains the provisional home for shared intake.

### Principle provenance and decision rationale

Every material new or revised factory principle must have a durable rationale alongside the rule. Record:
- the originating resource (author, title, date if known, and link), or the internal observation/incident that motivated it;
- the problem, evidence and reasoning behind adoption;
- what is adopted, adapted or deliberately rejected, and why;
- the intended scope, limitations and success/validation criteria;
- the decision status and review reference (e.g., PR or decision record).

Distinguish external inspiration from our own decisions and observed results. Don't invent a source or imply that a proposed practice has been validated. Preserve useful references in the PR description so reviewers can understand the change, but keep the reviewed principle and rationale in the versioned repository as the durable source of truth. Use a concise decision record only when the rationale needs more space; avoid maintaining duplicate catalogs.

Read this document and existing repository instructions before meaningful work. Each repository should have a short local AGENTS.md contract linking to a reviewed version of these principles and defining its product-specific gates. Keep local essential rules available even when cross-repository access fails. Record proposed changes through review, pin the adopted revision and propagate deliberately; never silently overwrite local contracts. The factory's current game-template repository is the provisional home for this cross-product document; a neutral canonical repository can be introduced when justified.
