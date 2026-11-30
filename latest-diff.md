<!-- has_changes=true date=2026-11-30 -->
# Exchange API Changelog Diff

Generated: 2026-11-30 (Asia/Shanghai)

## Summary

- [CHANGED] **Binance Spot** (`binance-spot`): 22 diff lines

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (221212 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [OK] Bybit V5 (`bybit`): no change (101511 bytes)

- [CHANGED] **KuCoin (Spot + Futures)** (`kucoin`): 17 diff lines

- [FAIL] **Gate.io Spot WebSocket v4** (`gate-spot-ws`): HTTPError

- [FAIL] **Gate.io Futures WebSocket v4** (`gate-futures-ws`): HTTPError



## Changes

### Binance Spot (`binance-spot`)
- Source: https://developers.binance.com/docs/binance-spot-api-docs/CHANGELOG
- Raw: https://raw.githubusercontent.com/binance/binance-spot-api-docs/master/CHANGELOG.md

```diff
diff --git a/changelogs/binance-spot.txt b/changelogs/binance-spot.txt
index 4f9fb9f..104a528 100644
--- a/changelogs/binance-spot.txt
+++ b/changelogs/binance-spot.txt
@@ -1,5 +1,16 @@
 # CHANGELOG for Binance's API
 
-**Last Updated: 2026-11-24**
+**Last Updated: 2026-11-30**
+
+### 2026-11-30
+
+The following will occur on **2026-12-15 at approximately 07:00 UTC**.
+
+- The update speed of the below SBE Market Data Streams will be changed **from 20ms to 10ms**:
+  - SBE Market Data Streams:
+    [Diff Depth Streams](sbe-market-data-streams.md#diff-depth-streams)
+  - FIX SBE: [MarketDataIncrementalDepth](fix-api.md#marketdataincrementaldepth)
+
+---
 
 ### 2026-11-24

```

### KuCoin (Spot + Futures) (`kucoin`)
- Source: https://www.kucoin.com/docs-new/change-log
- Raw: https://www.kucoin.com/docs-new/change-log

```diff
diff --git a/changelogs/kucoin.txt b/changelogs/kucoin.txt
index 4b5fdc1..7e16311 100644
--- a/changelogs/kucoin.txt
+++ b/changelogs/kucoin.txt
@@ -1,2 +1,12 @@
+2026.12.03#
+Update UTA WebSocket V2 Order Book - increment@10ms (500-level depth incremental updates)
+1.
+First snapshot after subscription
+The first snapshot after subscription now returns the latest snapshot data directly, eliminating first-snapshot latency. Subsequent push data can simply be applied as incremental updates on top of the snapshot.
+2.
+Incremental update optimization
+Incremental update messages will no longer include ineffective changes within the 500 levels: if a level changes within a 10 ms window and then reverts to the value from the last snapshot, that change will no longer be pushed.
+Example:
+Within a 10 ms window, a new order creates a new price level within the 500 levels, but the order is subsequently canceled or fully filled, returning the level to the same state as the snapshot from 10ms earlier. This is treated as an ineffective change, and no message will be pushed for it (previously, a message with size=0 would have been pushed for that level).
 2026.11.20#
 [Modify] UTA REST Get Symbol

```
