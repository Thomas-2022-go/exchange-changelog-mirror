<!-- has_changes=true date=2026-12-16 -->
# Exchange API Changelog Diff

Generated: 2026-12-16 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147490 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [CHANGED] **OKX V5** (`okx`): 97 diff lines

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 11 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [OK] Gate.io Spot WebSocket v4 (`gate-spot-ws`): no change (259334 bytes)

- [OK] Gate.io Futures WebSocket v4 (`gate-futures-ws`): no change (313552 bytes)



## Changes

### OKX V5 (`okx`)
- Source: https://www.okx.com/docs-v5/log_zh/
- Raw: https://www.okx.com/docs-v5/log_zh/

```diff
diff --git a/changelogs/okx.txt b/changelogs/okx.txt
index c3e2767..0f23b6a 100644
--- a/changelogs/okx.txt
+++ b/changelogs/okx.txt
@@ -22,10 +22,34 @@ REST API 不受影响。
 | 错误码 | 错误消息
 | 64010 | WebSocket 8443 端口即将下线，请迁移至 443 端口。
+信号复制新增 API 接口
+最后更新：2026 年 5 月 14 日
+OKX 将为信号复制（订单分享）功能新增 API 支持。API 用户现在可以通过传入订单 ID，以编程方式生成通用分享短链。短链将订单参数（合约、方向、杠杆、价格、止盈止损等）存储在服务端。接收方打开链接后，OKX App 下单面板将自动填入对应参数。
+此功能仅支持 USDT 保证金永续合约，使用前需确保账户已开启信号复制功能。
+生成信号复制短链
+- 生成信号复制短链
+- 新增接口 POST /api/v5/copytrade/create-sgl-link。
+- 请求体中传入 orderId 和 instId，订单必须属于请求账户。
+- 仅支持 USDT 保证金永续合约（instId 以 -USDT-SWAP 结尾），其他产品类型将返回错误。
+- 返回 shortLink——通用 OKX App 短链，接收方打开后下单面板将自动填入对应订单参数。
+- 限速：每用户每秒 10 次。
+请求示例
+POST /api/v5/copytrade/create-sgl-link body { "orderId": "3556007031710728192", "instId": "ADA-USDT-SWAP" }
+请求参数
+| 参数名 | 类型 | 是否必须 | 描述
+| orderId | String | 是 | 订单 ID，必须属于请求账户。
+| instId | String | 是 | 产品 ID，如 BTC-USDT-SWAP，仅支持 USDT 保证金永续合约。
+返回示例
+{ "code": "0", "data": [ { "shortLink": "https://www.okx.com/ul/1xJ7nV" } ], "msg": "" }
+返回参数
+| 参数名 | 类型 | 描述
+| shortLink | String | 通用分享短链。接收方在 OKX App 中打开该链接后，下单面板将自动填入对应的订单参数。
+2026-12-16
 SBE 交易及私有数据
-最近更新：2026 年 12 月 3 日
-欧易已于 2026 年 11 月 13 日在模拟交易环境上线简单二进制编码（Simple Binary Encoding，SBE）交易服务，以及私有订单与成交数据服务。下方新版 XML 模板已于 2026 年 12 月 3 日上线模拟交易环境，相关服务将于 2026 年 12 月 16 日上线生产环境。
+最近更新：2026 年 12 月 16 日
+详细接入说明请参阅 SBE 接入说明。
+欧易已于 2026 年 11 月 13 日在模拟交易环境上线简单二进制编码（Simple Binary Encoding，SBE）交易服务，以及私有订单与成交数据服务。下方新版 XML 模板已于 2026 年 12 月 3 日上线模拟交易环境，相关服务已于 2026 年 12 月 16 日上线生产环境。
 现有 REST API 和 JSON WebSocket API 不受影响。
 新增 SBE 服务
-新版 XML 模板：已于 2026 年 12 月 3 日在模拟交易环境生效，将于 2026 年 12 月 16 日在生产环境生效。
+新版 XML 模板：已于 2026 年 12 月 3 日在模拟交易环境生效，已于 2026 年 12 月 16 日在生产环境生效。
 | 服务 | WebSocket 地址 | 新版 XML 模板
 | 交易 | 生产环境: wss://ws.okx.com/ws/v5/trade-sbe
@@ -34,13 +58,10 @@ SBE 交易及私有数据
 模拟交易环境: wss://wspap.okx.com/ws/v5/private-sbe | okx_sbe_trade_private_orders_2_0.xml
 okx_sbe_trade_private_fills_1_1.xml
-旧版模拟交易环境 XML 模板（已于 2026 年 12 月 3 日替换）
-- 交易: okx_sbe_trade_2_0.xml
-- 私有数据（orders 和 fills）: okx_sbe_private_1_1.xml
 /ws/v5/trade-sbe 和 /ws/v5/private-sbe 两个 WebSocket 服务共享连接频率限制：每个 IP 每 5 分钟最多发起 500 次连接请求。
-登录方式与现有的 SBE 行情数据服务一致。客户端需在 WebSocket HTTP Upgrade 请求头中提供 API key 和签名以完成鉴权。
+登录方式参见 SBE 登录鉴权。客户端需在 WebSocket HTTP Upgrade 请求头中提供 API key 和签名以完成鉴权。
 JSON 控制消息使用 opcode 为 1 的文本帧，SBE 消息使用 opcode 为 2 的二进制帧。
 相比 JSON 服务，SBE 消息的字段有所精简。完整的消息结构及字段定义请参考 XML 模板。
 XML 模板更新
-以下更新已于 2026 年 12 月 3 日上线模拟交易环境并替换旧版协议，将于 2026 年 12 月 16 日上线生产环境。模拟交易环境请使用新版 XML 模板及对应的编码器和解码器。请在 12 月 16 日前完成生产环境接入适配，并在生产服务上线时切换至新版模板。
+以下更新已于 2026 年 12 月 3 日上线模拟交易环境并替换旧版协议，已于 2026 年 12 月 16 日上线生产环境。生产环境和模拟交易环境均请使用新版 XML 模板及对应的编码器和解码器。
 交易：okx_sbe_trade_order_entry_standard_3_0.xml
 - Schema id 从 2 调整为 3，version 仍为 0，semanticVersion 调整为 3.0.0。
@@ -56,5 +77,5 @@ XML 模板更新
 - fills 频道通过独立 XML 文件提供，消息结构和编码保持不变；Schema 仍为 id="1"、version="1"、semanticVersion="1.1.0"。
 SBE 交易
-SBE 交易服务已在模拟交易环境支持以下操作：
+SBE 交易服务已在生产环境和模拟交易环境支持以下操作：
 - 下单及批量下单
 - 改单及批量改单
@@ -62,30 +83,8 @@ SBE 交易服务已在模拟交易环境支持以下操作：
 批量操作最多支持 20 笔订单。SBE 交易支持 CASH 和 CROSS 交易模式。如需使用其他交易模式，请继续使用 JSON WebSocket 交易 API。
 SBE 私有数据
-SBE 私有数据服务已在模拟交易环境支持以下频道：
+SBE 私有数据服务已在生产环境和模拟交易环境支持以下频道：
 - orders：创建订单或订单状态发生变化时推送更新。
 - fills：推送订单簿成交事件，仅面向 VIP4 及以上用户开放。
 两个频道首次订阅时均不推送快照。订阅请求及响应仍采用 JSON 格式，频道数据采用 SBE 编码。orders 频道支持按 instType 过滤，instIdCode 非必填；fills 频道的 instIdCode 也非必填。
-信号复制新增 API 接口
-最后更新：2026 年 5 月 14 日
-OKX 将为信号复制（订单分享）功能新增 API 支持。API 用户现在可以通过传入订单 ID，以编程方式生成通用分享短链。短链将订单参数（合约、方向、杠杆、价格、止盈止损等）存储在服务端。接收方打开链接后，OKX App 下单面板将自动填入对应参数。
-此功能仅支持 USDT 保证金永续合约，使用前需确保账户已开启信号复制功能。
-生成信号复制短链
-- 生成信号复制短链
-- 新增接口 POST /api/v5/copytrade/create-sgl-link。
-- 请求体中传入 orderId 和 instId，订单必须属于请求账户。
-- 仅支持 USDT 保证金永续合约（instId 以 -USDT-SWAP 结尾），其他产品类型将返回错误。
-- 返回 shortLink——通用 OKX App 短链，接收方打开后下单面板将自动填入对应订单参数。
-- 限速：每用户每秒 10 次。
-请求示例
-POST /api/v5/copytrade/create-sgl-link body { "orderId": "3556007031710728192", "instId": "ADA-USDT-SWAP" }
-请求参数
-| 参数名 | 类型 | 是否必须 | 描述
-| orderId | String | 是 | 订单 ID，必须属于请求账户。
-| instId | String | 是 | 产品 ID，如 BTC-USDT-SWAP，仅支持 USDT 保证金永续合约。
-返回示例
-{ "code": "0", "data": [ { "shortLink": "https://www.okx.com/ul/1xJ7nV" } ], "msg": "" }
-返回参数
-| 参数名 | 类型 | 描述
-| shortLink | String | 通用分享短链。接收方在 OKX App 中打开该链接后，下单面板将自动填入对应的订单参数。
 2026-12-07
 节点 API 更新（CPS）

```

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index 5d2fc45..f715793 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -1,2 +1,6 @@
+2026-12-15​
+REST API​
+- Get Instruments Info [UPDATE]
+  - Add response field priceFilter.tickSizeStep for category=option, including min, max, and tickSize.
 2026-12-10​
 - primary-ws host stops "/v5/public/*" connection [UPDATE]

```
