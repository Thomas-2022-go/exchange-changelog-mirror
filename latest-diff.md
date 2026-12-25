<!-- has_changes=true date=2026-12-25 -->
# Exchange API Changelog Diff

Generated: 2026-12-25 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147849 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [CHANGED] **OKX V5** (`okx`): 13 diff lines

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 20 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (51127 bytes)

- [OK] Gate.io Spot WebSocket v4 (`gate-spot-ws`): no change (259334 bytes)

- [OK] Gate.io Futures WebSocket v4 (`gate-futures-ws`): no change (313552 bytes)



## Changes

### OKX V5 (`okx`)
- Source: https://www.okx.com/docs-v5/log_zh/
- Raw: https://www.okx.com/docs-v5/log_zh/

```diff
diff --git a/changelogs/okx.txt b/changelogs/okx.txt
index cacd04a..6b09841 100644
--- a/changelogs/okx.txt
+++ b/changelogs/okx.txt
@@ -1,6 +1,6 @@
 待发布内容
 公司行动CA拆股和合股新增订单及成交记录
-最近更新：2026年12月22日
-股票股息，普通拆股／合股、Pre-IPO contract rebase（特殊拆股），系统将为每个受影响的仓位生成两笔订单记录，分别对应平旧仓和开新仓，方便您核对调整前后的价格和数量。本次更新将于 2026年12月29日 上线。
+最近更新：2026年12月24日
+股票股息，普通拆股／合股、Pre-IPO contract rebase（特殊拆股），系统将为每个受影响的仓位生成两笔订单记录，分别对应平旧仓和开新仓，方便您核对调整前后的价格和数量。本次更新将于 2027年1月5日 上线。
 这些记录仅反映实际调整结果，不参与撮合，也不会额外产生费用。上线前的调整不补录。
 订单推送与查询

```

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index dc6994e..7cce407 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -1,2 +1,15 @@
+2026-12-24​
+REST API​
+- Get Order History [UPDATE]
+  - Add a new response field isPLP
+- Get Open & Closed Orders [UPDATE]
+  - Add a new response field isPLP
+- Get Instruments Info [UPDATE]
+  - Add a new response field isPLP & speedBumpMs
+- Get Account Instruments Info [UPDATE]
+  - Add a new response field isPLP & speedBumpMs
+Websocket API​
+- Order [UPDATE]
+  - Add a new response field isPlp
 2026-12-18​
 REST API​

```
