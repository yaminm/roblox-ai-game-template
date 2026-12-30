# Mobile games

[Factory](README.md) · [Game design candidate GF-001](../RESOURCE_REGISTRY.md) · [Record](milestone.md)

Start with Mobile-Game-Factory-v0.2.1.zip. Identify the game, exact build, viewport and input type. Preserve game-specific controls and level rules in the package.

## Pilot on Night Shift

1. Replay a known level with an expected win and a failed attempt. Retry and confirm that transient state resets while earned progress follows the game rules.
2. At the smallest supported portrait size and a wider phone size, check the active control bounds, overlays and actual touch coordinates. Test center and edge taps. Each valid tap should cause one intended action.
3. On a physical phone, background the game, return and retry. Record device, browser, accidental taps and whether the player could recover.
4. Observe an unaided first round. Record where the player hesitated, the action they tried and why they chose to replay or stop. Keep stopping easy.

Try any proposed shared input fix on Drift before promoting it. Automated viewport results cover layout only. Keep device and player observations pending until performed.
