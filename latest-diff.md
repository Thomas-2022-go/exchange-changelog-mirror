<!-- has_changes=true date=2026-12-07 -->
# Exchange API Changelog Diff

Generated: 2026-12-07 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147490 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (222027 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 16 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [FAIL] **Gate.io Spot WebSocket v4** (`gate-spot-ws`): HTTPError

- [FAIL] **Gate.io Futures WebSocket v4** (`gate-futures-ws`): HTTPError



## Changes

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index 3c30f03..a225162 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -1,2 +1,11 @@
+2026-12-07​
+REST API​
+- TM-Onchain Appeal [NEW]
+  - Launch TM-Onchain compliance appeal OpenAPI for Broker master-sub accounts (Global site). REST endpoints: get appeal list / detail, commit appeal.
+- File Upload [NEW]
+  - Launch generic File Upload OpenAPI: get upload sign and report upload complete. Used by TM-Onchain appeal and other scenarios.
+Websocket API​
+- Appeal Status Push [NEW]
+  - New private topic fiat.compliance.appeal. Push appeal status changes to the Broker master account.
 2026-12-03​
 REST API​

```
