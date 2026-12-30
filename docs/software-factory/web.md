# Web products

[Factory](README.md) · [WattFit](https://github.com/yaminm/wattfit) · [Prior observations](../CROSS_PRODUCT_LEARNINGS.md)

## Pilot on WattFit

Start in Hebrew on a narrow phone with no CSV. The user should find the instructions, know what to request before leaving, and resume the comparison after returning.

| Scenario | Earliest useful check | Evidence still needed |
| --- | --- | --- |
| No file yet | Browser test checks visible guidance, readable RTL layout and a reachable manual path | Unaided user finds the next step |
| External site and delayed email | Simulate leaving and returning. Check that the guide can be resumed and waiting guidance remains available | Physical phone round trip through the actual browser |
| Wrong file followed by valid input | Reject a malformed fixture with recovery instructions. Load a synthetic known profile and compare totals with a hand calculation | Authorized representative data for compatibility claims |
| Pricing change | Pin tariff date and independently calculate a boundary case | Verify the deployed revision and applicable date before claiming live results |

Store only sanitized fixtures and aggregate observations. Keep raw bills, account details and consumption histories out of shared records. Separate preview evidence from production verification.
