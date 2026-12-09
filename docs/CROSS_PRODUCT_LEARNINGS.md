# Cross-product lessons — initial evidence
2026-12-09. These are product observations translated into reusable controls, not claims that all controls have already been validated.

| Observation | General failure class | Proposed reusable control | Evidence / status |
| --- | --- | --- | --- |
| PDF upload technically worked on synthetic fixtures but value over manual entry and compatibility across supplier bills were unproven. | Feature breadth mistaken for readiness. | Require value hypothesis, representative real-data acceptance and public enablement decision; defer with re-entry criteria. | Public PDF disabled in proposed WattFit 0.15.1; real-bill validation deferred. |
| Brand styles overrode mobile grid; estimator crushed into a narrow second column despite prior overflow checks. | CSS cascade / superficial responsive acceptance. | Verify component geometry, width, touch/interaction at actual target breakpoints; inspect rendered mobile screens. | Geometry checks added at nine widths; real-device acceptance remains distinct. |
| Users repeatedly flagged disconnected forms, excessive whitespace, duplicated guide navigation and settings ahead of results. | Local component polish without journey-level composition. | Review complete journey, value-first hierarchy, contextual help, shared composition rules, screenshot review. | UI changes and browser regressions in WattFit; continue user validation. |
| Changing report tabs shifted scroll; hidden guide steps reserved space. | Hidden state / navigation interactions overlooked. | Regression for viewport position, only active content contributes to layout, recovery states. | Browser checks added; retain in future UI work. |
| File acquisition was not obvious next to upload. | Asking for an input before explaining how to obtain it. | At every prerequisite, show acquisition path, short instructions and fallback at point of need. | Direct official link and manual fallback added. |
| Frequent small pushes exhausted deployment quota; passing tests and preview were reported separately from production. | Release churn and conflated evidence states. | Batch coherent changes, respect limits, verify exact release state, distinguish queued/preview/production. | Adopt for future releases; do not bypass quota. |

Review after the next meaningful milestone. Promote controls into executable tests or repository contracts where they are appropriate, not into a new service by default.
