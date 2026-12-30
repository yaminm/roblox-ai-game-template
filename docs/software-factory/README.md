# Software Factory

Start here when a product needs a decision, a new resource arrives, or a milestone closes. This directory coordinates the shared work across Roblox, mobile games and web. The template hosts the index provisionally. A product adopts a revision through its own review.

## Find the right record

| Question | Update this record | What belongs there |
| --- | --- | --- |
| What should every product do? | [Shared principles](../SOFTWARE_FACTORY_PRINCIPLES.md) | Reviewed rule, rationale, scope and exceptions |
| Someone shared an article. What did we decide? | [Resource registry](../RESOURCE_REGISTRY.md) | Deduplicated source, access, evaluation and next decision |
| Did a problem recur? | [Cross-product lessons](../CROSS_PRODUCT_LEARNINGS.md) | Observation, proposed control, verification and limits |
| Did delivery improve? | [Metric definitions](../FACTORY_METRICS.md) and [milestone record](milestone.md) | Accepted outcome, effort, interventions, blocked time and regressions |

## Choose a product

| Domain | Working context | First acceptance question |
| --- | --- | --- |
| [Roblox](roblox.md) | Template, validation lab, Parcel Post | Can two players complete independent deliveries? |
| [Mobile games](mobile.md) | Mobile Game Factory v0.2.1, Night Shift and Drift | Can a new player start, act and retry on a small phone? |
| [Web](web.md) | WattFit | Can someone without a consumption file reach a useful comparison? |

## From intake to adoption

1. Read the local contract and select one user journey. Record the build and one observable success condition. Choose the earliest check that can catch the likely failure.
2. Run the smallest useful experiment. Save the observed result locally. Label automated, real-device, human and production evidence separately.
3. At milestone close, use the [record](milestone.md) in the product's existing handoff. For a recurring or high-impact failure, link the observation to a proposed control. Test that it detects the original failure and accepts the fix.
4. Promote a shared rule by review with rationale and evidence. For each consumer, pin the reviewed commit in its local instructions, keep essential checks available offline and record the adoption PR. If rollback is needed, restore the previous pin and local checks.

## Adoption ledger

| Consumer | Evidence available | Next decision |
| --- | --- | --- |
| Roblox template | [Operating model #3](https://github.com/yaminm/roblox-ai-game-template/pull/3) and [intake #5](https://github.com/yaminm/roblox-ai-game-template/pull/5) merged | Pilot this index on the next milestone |
| Validation lab and Parcel Post | [Lab role #2](https://github.com/yaminm/roblox-ai-template-validation/pull/2) and [product role #4](https://github.com/yaminm/parcel-post/pull/4) merged | Verify a consumer can follow a reviewed pin |
| Mobile games | Local package identified. Hub adoption pending | Record a physical-device run with build ID |
| WattFit | Earlier observations in shared lessons. Hub adoption pending | Capture a first-time CSV acquisition test |

The reason for this index is repeated uncertainty about where discoveries and decisions live. Trial it by tracing the next resource from intake to a decision and locating its evidence from a second product. Keep one copy of each decision. Revisit a neutral repository when consumers need independent versioning. Track automation in [issue #4](https://github.com/yaminm/roblox-ai-game-template/issues/4).
