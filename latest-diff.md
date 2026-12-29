<!-- has_changes=true date=2026-12-29 -->
# Exchange API Changelog Diff

Generated: 2026-12-29 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147849 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (223662 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 16 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (51127 bytes)

- [OK] Gate.io Spot WebSocket v4 (`gate-spot-ws`): no change (259334 bytes)

- [OK] Gate.io Futures WebSocket v4 (`gate-futures-ws`): no change (313552 bytes)



## Changes

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index 7cce407..660161d 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -1,2 +1,11 @@
+2026-12-29​
+- RPI feature, deprecated
+- PLP is instroduced for selected tradfi perps
+REST API​
+- Get Order History [UPDATE]
+  - Add response field optionTaxMarkupFee: option order tax markup fee amount as a decimal string. Returned only for category=option when a tax markup fee is recorded; a recorded zero amount is returned as "0".
+- Get Earning [UPDATE]
+  - Add response field details.taxMarkupEarning: amount collected for tax remittance (Options only).
+  - Clarify that details.earning already includes taxMarkupEarning. Do not add it again.
 2026-12-24​
 REST API​

```
