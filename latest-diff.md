<!-- has_changes=true date=2026-12-10 -->
# Exchange API Changelog Diff

Generated: 2026-12-10 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147490 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (222630 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 15 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [FAIL] **Gate.io Spot WebSocket v4** (`gate-spot-ws`): HTTPError

- [FAIL] **Gate.io Futures WebSocket v4** (`gate-futures-ws`): HTTPError



## Changes

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index a225162..5d2fc45 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -1,2 +1,10 @@
+2026-12-10​
+- primary-ws host stops "/v5/public/*" connection [UPDATE]
+- Get Bybit Server Time [UPDATE]
+  - Add a new response field timeMicro
+- Withdraw [UPDATE]
+  - Remove the request field beneficiary & transactionPurpose, please always use questionnaire for travel rule
+- Questionnaire - Brazil [NEW]
+  - Add an isolated page of travel rule questionnaire for Brazil international account & Bybit global kyc=BRA users
 2026-12-07​
 REST API​

```
