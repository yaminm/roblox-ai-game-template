# Roblox delivery

[Factory](README.md) · [Vision](../FACTORY_VISION.md) · [Testing](../TESTING.md) · [Validation lab](https://github.com/yaminm/roblox-ai-template-validation) · [Parcel Post](https://github.com/yaminm/parcel-post)

The template owns reusable development controls. The lab tries them on a clean consumer. The game owns balance, progression and player evidence.

## Pilot on Parcel Post

- In a deterministic server test, retry delivery of one parcel. Expect exactly one reward. Attempt delivery by a different owner and expect no state change.
- In Studio with two clients, claim the same parcel concurrently. Capture the winner, both balances and the losing client's recovery. Then deliver separate parcels and verify isolation.
- Keep Studio memory profiles distinct from persistence evidence. Report save and reload independently against an approved test store.
- Use the GF-001 candidate in the [registry](../RESOURCE_REGISTRY.md) for a first-player observation. Record whether the player found the first destination without guidance. Leave enjoyment unknown without player feedback.

If the lab reproduces a product failure on a fresh consumer, propose a template regression with both failing and passing evidence. Keep game-specific fixes local.
