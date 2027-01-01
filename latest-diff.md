<!-- has_changes=true date=2027-01-01 -->
# Exchange API Changelog Diff

Generated: 2027-01-01 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147849 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (223662 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 23 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (51127 bytes)

- [OK] Gate.io Spot WebSocket v4 (`gate-spot-ws`): no change (263632 bytes)

- [OK] Gate.io Futures WebSocket v4 (`gate-futures-ws`): no change (319487 bytes)



## Changes

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index 79d392b..848fc04 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -5,4 +5,9 @@ REST API​
 - Get Trade History [UPDATE]
   - Add response field optionTaxMarkupFee: tax markup fee for this option execution as a decimal string. Returned only for category=option when a tax markup fee is recorded; a recorded zero amount is returned as "0".
+- Batch Place Order [UPDATE]
+  - Added a note that batch order placement does not currently support API key symbol whitelists.
+Websocket API​
+- WS order entry: Batch Create/Amend/Cancel Order [UPDATE]
+  - Added a note that batch order placement does not currently support API key symbol whitelists.
 2026-12-29​
 - RPI feature, deprecated
@@ -84,4 +89,8 @@ REST API​
 - Get Instruments Info [UPDATE]
   - Add response field priceFilter.tickSizeStep for category=option, including min, max, and tickSize.
+2026-12-11​
+Websocket API​
+- SBE Market Data [UPDATE]
+  - Singapore dedicated MMWS hosts have been taken offline. SBE connection limits now apply to Tokyo dedicated MMWS hosts only.
 2026-12-10​
 - primary-ws host stops "/v5/public/*" connection [UPDATE]

```
