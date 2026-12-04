<!-- has_changes=true date=2026-12-04 -->
# Exchange API Changelog Diff

Generated: 2026-12-04 (Asia/Shanghai)

## Summary

- [CHANGED] **Binance Spot** (`binance-spot`): 20 diff lines

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [CHANGED] **OKX V5** (`okx`): 45 diff lines

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 20 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [FAIL] **Gate.io Spot WebSocket v4** (`gate-spot-ws`): HTTPError

- [FAIL] **Gate.io Futures WebSocket v4** (`gate-futures-ws`): HTTPError



## Changes

### Binance Spot (`binance-spot`)
- Source: https://developers.binance.com/docs/binance-spot-api-docs/CHANGELOG
- Raw: https://raw.githubusercontent.com/binance/binance-spot-api-docs/master/CHANGELOG.md

```diff
diff --git a/changelogs/binance-spot.txt b/changelogs/binance-spot.txt
index 104a528..adaf795 100644
--- a/changelogs/binance-spot.txt
+++ b/changelogs/binance-spot.txt
@@ -1,5 +1,14 @@
 # CHANGELOG for Binance's API
 
-**Last Updated: 2026-11-30**
+**Last Updated: 2026-12-03**
+
+### 2026-12-03
+
+- Documentation correction: `aboveIcebergQty` and `belowIcebergQty` are `DECIMAL`. They were
+  previously documented as `LONG`. API behavior is unchanged. This affects the following requests:
+  - REST API: [`POST /api/v3/orderList/oco`](rest-api.md#new-order-list---oco-trade)
+  - WebSocket API: [`orderList.place.oco`](web-socket-api.md#place-new-order-list---oco-trade)
+
+---
 
 ### 2026-11-30

```

### OKX V5 (`okx`)
- Source: https://www.okx.com/docs-v5/log_zh/
- Raw: https://www.okx.com/docs-v5/log_zh/

```diff
diff --git a/changelogs/okx.txt b/changelogs/okx.txt
index 6410e25..c7c1da2 100644
--- a/changelogs/okx.txt
+++ b/changelogs/okx.txt
@@ -23,9 +23,9 @@ REST API 不受影响。
 | 64010 | WebSocket 8443 端口即将下线，请迁移至 443 端口。
 SBE 交易及私有数据
-最近更新：2026 年 11 月 26 日
-欧易已于 2026 年 11 月 13 日在模拟交易环境上线简单二进制编码（Simple Binary Encoding，SBE）交易服务，以及私有订单与成交数据服务。下方新版 XML 模板将于 2026 年 12 月 3 日上线模拟交易环境，相关服务将于 2026 年 12 月 16 日上线生产环境。
+最近更新：2026 年 12 月 3 日
+欧易已于 2026 年 11 月 13 日在模拟交易环境上线简单二进制编码（Simple Binary Encoding，SBE）交易服务，以及私有订单与成交数据服务。下方新版 XML 模板已于 2026 年 12 月 3 日上线模拟交易环境，相关服务将于 2026 年 12 月 16 日上线生产环境。
 现有 REST API 和 JSON WebSocket API 不受影响。
 新增 SBE 服务
-新版 XML 模板：2026 年 12 月 3 日模拟交易环境生效，2026 年 12 月 16 日生产环境生效。
+新版 XML 模板：已于 2026 年 12 月 3 日在模拟交易环境生效，将于 2026 年 12 月 16 日在生产环境生效。
 | 服务 | WebSocket 地址 | 新版 XML 模板
 | 交易 | 生产环境: wss://ws.okx.com/ws/v5/trade-sbe
@@ -34,5 +34,5 @@ SBE 交易及私有数据
 模拟交易环境: wss://wspap.okx.com/ws/v5/private-sbe | okx_sbe_trade_private_orders_2_0.xml
 okx_sbe_trade_private_fills_1_1.xml
-当前模拟交易环境使用的 XML 模板（2026 年 12 月 3 日更新前）
+旧版模拟交易环境 XML 模板（已于 2026 年 12 月 3 日替换）
 - 交易: okx_sbe_trade_2_0.xml
 - 私有数据（orders 和 fills）: okx_sbe_private_1_1.xml
@@ -42,5 +42,5 @@ JSON 控制消息使用 opcode 为 1 的文本帧，SBE 消息使用 opcode 为
 相比 JSON 服务，SBE 消息的字段有所精简。完整的消息结构及字段定义请参考 XML 模板。
 XML 模板更新
-以下更新将于 2026 年 12 月 3 日上线模拟交易环境，并于 2026 年 12 月 16 日上线生产环境。模拟交易环境将于 12 月 3 日直接切换至新版协议，替换旧版协议。请按环境及生效日期选择 XML 模板，提前完成新版编码器和解码器适配，并在对应环境更新生效时切换至新版。
+以下更新已于 2026 年 12 月 3 日上线模拟交易环境并替换旧版协议，将于 2026 年 12 月 16 日上线生产环境。模拟交易环境请使用新版 XML 模板及对应的编码器和解码器。请在 12 月 16 日前完成生产环境接入适配，并在生产服务上线时切换至新版模板。
 交易：okx_sbe_trade_order_entry_standard_3_0.xml
 - Schema id 从 2 调整为 3，version 仍为 0，semanticVersion 调整为 3.0.0。
@@ -56,5 +56,5 @@ XML 模板更新
 - fills 频道通过独立 XML 文件提供，消息结构和编码保持不变；Schema 仍为 id="1"、version="1"、semanticVersion="1.1.0"。
 SBE 交易
-SBE 交易服务将支持以下操作：
+SBE 交易服务已在模拟交易环境支持以下操作：
 - 下单及批量下单
 - 改单及批量改单
@@ -62,5 +62,5 @@ SBE 交易服务将支持以下操作：
 批量操作最多支持 20 笔订单。SBE 交易支持 CASH 和 CROSS 交易模式。如需使用其他交易模式，请继续使用 JSON WebSocket 交易 API。
 SBE 私有数据
-SBE 私有数据服务将支持以下频道：
+SBE 私有数据服务已在模拟交易环境支持以下频道：
 - orders：创建订单或订单状态发生变化时推送更新。
 - fills：推送订单簿成交事件，仅面向 VIP4 及以上用户开放。

```

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index c5a542a..3c30f03 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -1,2 +1,15 @@
+2026-12-03​
+REST API​
+- Create Sub UID API Key [UPDATE]
+  - Grant Bybit Pay Orders permission at creation with permissions.FiatBitPay=["FaitPayOrder"] and readOnly=1. This applies to standard subaccounts (type=1) whose master account UID is on the Bybit Pay allowlist.
+- Modify Sub API Key [UPDATE]
+  - For eligible read-only subaccount keys, set permissions.FiatBitPay to ["FaitPayOrder"] to grant or [] to revoke. Set readOnly=1 and include any other permissions you want to retain.
+- Get API Key Information [UPDATE]
+  - Returns ["FaitPayOrder"] in permissions.FiatBitPay when the API key used to authenticate the request has the permission.
+- Get Sub Account All API Keys [UPDATE]
+  - For each subaccount key, permissions.FiatBitPay returns ["FaitPayOrder"] when granted. The field is [] or omitted when the permission has never been granted or has been revoked.
+- Get Order History [UPDATE]
+  - Omitting orderStatus now excludes Cancelled, Deactivated, and Rejected orders. These orders are available only for the past 24 hours when their statuses are explicitly requested.
+  - Pass multiple statuses as a comma-separated string, such as Filled,Cancelled. If any of those three statuses is included, the entire result set is limited to the most recent 10,000 orders across all requested statuses.
 2026-12-01​
 - Suspension of Spread Trading API

```
