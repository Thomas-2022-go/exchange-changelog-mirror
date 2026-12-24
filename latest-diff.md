<!-- has_changes=true date=2026-12-24 -->
# Exchange API Changelog Diff

Generated: 2026-12-24 (Asia/Shanghai)

## Summary

- [CHANGED] **Binance Spot** (`binance-spot`): 22 diff lines

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [CHANGED] **OKX V5** (`okx`): 28 diff lines

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [OK] Bybit V5 (`bybit`): no change (107467 bytes)

- [CHANGED] **KuCoin (Spot + Futures)** (`kucoin`): 34 diff lines

- [OK] Gate.io Spot WebSocket v4 (`gate-spot-ws`): no change (259334 bytes)

- [OK] Gate.io Futures WebSocket v4 (`gate-futures-ws`): no change (313552 bytes)



## Changes

### Binance Spot (`binance-spot`)
- Source: https://developers.binance.com/docs/binance-spot-api-docs/CHANGELOG
- Raw: https://raw.githubusercontent.com/binance/binance-spot-api-docs/master/CHANGELOG.md

```diff
diff --git a/changelogs/binance-spot.txt b/changelogs/binance-spot.txt
index adaf795..e2aecc9 100644
--- a/changelogs/binance-spot.txt
+++ b/changelogs/binance-spot.txt
@@ -1,5 +1,16 @@
 # CHANGELOG for Binance's API
 
-**Last Updated: 2026-12-03**
+**Last Updated: 2026-12-23**
+
+### 2026-12-23
+
+REST and WebSocket API:
+
+- Reminder that SBE 3:4 schema will be retired on 2027-01-07,
+  [6 months after being deprecated](faqs/sbe_faq.md#sbe-schema).
+- The [SBE lifecycle for Production](https://github.com/binance/binance-spot-api-docs/blob/master/sbe/schemas/sbe_schema_lifecycle_prod.json) has
+  been updated to reflect this change.
+
+---
 
 ### 2026-12-03

```

### OKX V5 (`okx`)
- Source: https://www.okx.com/docs-v5/log_zh/
- Raw: https://www.okx.com/docs-v5/log_zh/

```diff
diff --git a/changelogs/okx.txt b/changelogs/okx.txt
index 8ad7fdf..cacd04a 100644
--- a/changelogs/okx.txt
+++ b/changelogs/okx.txt
@@ -24,12 +24,12 @@
 - GET / 获取成交明细（近三个月）
 WebSocket 8443 端口下线
-最近更新：2026年10月22日
+最近更新：2026年12月23日
 为配合网络基础设施升级，欧易将停止接受 8443 端口的 WebSocket 连接，Colo 连接同样适用：
-- 公网：2026年10月31日
-- Colo：2026年11月16日
+- 公网：2027年1月11日
+- Colo：2027年1月11日
 所有受影响的域名（包括 Colo）现已支持 443 端口，在上述日期之前两个端口均可正常连接。
 不兼容变更
 上述日期之后，连接 8443 端口将失败。请从 WebSocket 地址中删除 :8443。只需修改端口，域名和路径保持不变。wss:// 默认使用 443 端口，显式指定 :443 同样可以连接。本次调整适用于所有路径，包括 /ws/v5/public、/ws/v5/private、/ws/v5/business，以及 Global 站的 /ws/v5/public-sbe。
-- 公网，自 2026年10月31日 起
+- 公网，自 2027年1月11日 起
   - 实盘
     - 变更前：wss://ws.okx.com:8443/ws/v5/public
@@ -38,5 +38,5 @@ WebSocket 8443 端口下线
     - 变更前：wss://wspap.okx.com:8443/ws/v5/public
     - 变更后：wss://wspap.okx.com/ws/v5/public
-- Colo，自 2026年11月16日 起
+- Colo，自 2027年1月11日 起
   - 所有使用 8443 端口的 Colo WebSocket 连接。
 REST API 不受影响。

```

### KuCoin (Spot + Futures) (`kucoin`)
- Source: https://www.kucoin.com/docs-new/change-log
- Raw: https://www.kucoin.com/docs-new/change-log

```diff
diff --git a/changelogs/kucoin.txt b/changelogs/kucoin.txt
index 7e16311..9b04380 100644
--- a/changelogs/kucoin.txt
+++ b/changelogs/kucoin.txt
@@ -1,2 +1,29 @@
+2026.12.23#
+[Add] UTA WebSocket V2 returns connId.
+After a successful connection, the welcome message of both public and private channels includes a new connId field, which is assigned by the connected KuCoin server and is unique within that server. Except for push messages, all subsequent ACK responses (including pong, subscribe/unsubscribe acknowledgments, and authentication responses) include the connId of the current connection.
+[Add] UTA REST V2 Set DCP
+Added endpoint: POST /api/ua/v2/account/set-dcp. Use it to set or unset DCP. timeout supports -1 (unset) or 10–86400 seconds, and tradeType accepts SPOT / MARGIN / FUTURES. If tradeType is omitted or empty, all trade types are covered.
+[Add] UTA REST V2 Get DCP
+Use it to query the current DCP (Disconnection Protect) settings; data returns null when DCP is not set.
+[Add] API now supports a request time window (recvWindow）.
+Requests arriving after the declared window will be rejected to prevent execution at unexpected times; requests without the parameter remain unaffected.
+[Modify] UTA REST V2 Get Ticker now returns two additional fields — buyLimit (maximum buy price) and sellLimit (minimum sell price) — enable real-time retrieval of the price limit range.
+KuCoin applies price limit rules to spot and margin trading, dynamically calculating the maximum buy price and minimum sell price for each pair based on the index price and recent premium, with separate formulas for the first 5 minutes after listing and for pairs without index data.
+Limit orders outside the range will be rejected; The portion of market orders beyond the range will be canceled and the order may be partially filled. Per-pair parameters are available on the trading rules page.
+Help Center: https://www.kucoin.com/support/48142946142454
+[Modify] UTA REST V2 Get Symbol
+Updated the response of GET /api/ua/v2/market/instrument. The existing expiryTime field now also returns the delisting time of SPOT symbols and perpetual contracts, in addition to the expiry time of contracts with an expiry date. The value is a Unix timestamp in milliseconds: returned as an integer (int64) for SPOT, and as a string for FUTURES (unchanged). Populated once known/announced; null otherwise. Request parameters and URI remain unchanged.
+[Modify] UTA REST V2 Get Open Order List
+Added the optional request parameter cursor and the response field nextCursor to support cursor-based pagination. When cursor is not provided, page-number pagination behaves as before.
+[Modify] UTA REST V2 Get Trade History
+The maximum value of pageSize is increased from 200 to 1000. The default value remains unchanged. When pageSize is out of range, the error message is now "Invalid pageSize." (previously "Items per page must be between 1 and 200.").
+[Add] UTA REST V2 Set Collateral Assets
+Added endpoint: POST /api/ua/v2/account/set-collateral-assets. Use it to configure collateral assets in the Unified Account. type accepts all or custom, ccyList applies only in custom mode, and collateralEnabled controls whether collateral is enabled. Only collateral-enabled assets can be used in margin calculations, and USDT is a mandatory collateral asset that is automatically enabled by the system.
+[Add] UTA REST V2 Get Collateral Assets
+Added endpoint: GET /api/ua/v2/account/collateral-assets. Use it to query the current collateral asset configuration. You can filter by ccy (up to 20 currencies, comma-separated) and collateralEnabled; The response returns type and ccyList, including the collateral-enabled status of each currency.
+[Add] UTA WebSocket Public Channel Insurance
+Updated the existing channel to include insurance fund pool ADL status information. The channel pushes Symbol-level and all-symbol ADL trigger and stop events, with pool ID, settlement currency, covered symbols, current ADL symbols, balance, lossAbs, and lossPct. Balance uses the latest daily UTC 00:00 snapshot; lossAbs and lossPct are updated hourly.
+[Add] UTA REST Get Insurance Fund Pool Information
+Queries insurance fund pool information, including pool ID, settlement currency, covered contracts, balance, and current ADL status. The response includes poolId, settleCcy, symbols, lossAbs, lossPct, balance, adlSymbols, and adlTriggerTs.
 2026.12.03#
 Update UTA WebSocket V2 Order Book - increment@10ms (500-level depth incremental updates)

```
