<!-- has_changes=true date=2026-12-23 -->
# Exchange API Changelog Diff

Generated: 2026-12-23 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147490 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [CHANGED] **OKX V5** (`okx`): 45 diff lines

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [OK] Bybit V5 (`bybit`): no change (107467 bytes)

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [OK] Gate.io Spot WebSocket v4 (`gate-spot-ws`): no change (259334 bytes)

- [OK] Gate.io Futures WebSocket v4 (`gate-futures-ws`): no change (313552 bytes)



## Changes

### OKX V5 (`okx`)
- Source: https://www.okx.com/docs-v5/log_zh/
- Raw: https://www.okx.com/docs-v5/log_zh/

```diff
diff --git a/changelogs/okx.txt b/changelogs/okx.txt
index 0f23b6a..8ad7fdf 100644
--- a/changelogs/okx.txt
+++ b/changelogs/okx.txt
@@ -1,3 +1,26 @@
 待发布内容
+公司行动CA拆股和合股新增订单及成交记录
+最近更新：2026年12月22日
+股票股息，普通拆股／合股、Pre-IPO contract rebase（特殊拆股），系统将为每个受影响的仓位生成两笔订单记录，分别对应平旧仓和开新仓，方便您核对调整前后的价格和数量。本次更新将于 2026年12月29日 上线。
+这些记录仅反映实际调整结果，不参与撮合，也不会额外产生费用。上线前的调整不补录。
+订单推送与查询
+以下频道和接口的返回参数 category 将新增枚举值 rebase，用于标识公司行动CA拆股/合股触发的平/开仓订单。两笔订单的 ordId 不同，均直接以 filled 状态返回。订单频道分两次推送，请使用 ordId 去重。
+- WS / 订单频道
+- GET / 获取订单信息
+- GET / 获取历史订单记录（近七天）
+- GET / 获取历史订单记录（近三个月）
+订单频道（orders）推送的主要字段如下。
+| 参数名 | 类型 | 描述
+| category | String | rebase：公司行动CA拆股/合股触发的平/开仓
+| ordType | String | limit
+| state | String | filled，不推送 live 或 partially_filled 状态
+| px、avgPx、fillPx | String | 平旧仓或开新仓时的标记价格
+| sz、accFillSz、fillSz | String | 平旧仓或开新仓的实际数量
+| pnl、fillPnl | String | 平旧仓时返回已实现盈亏，开新仓时返回 0
+| tradeId、clOrdId、source、execType | String | 返回空字符串 ""
+成交明细查询
+以下接口将为每笔调整订单返回一条成交记录。每条成交记录的 tradeId 均为负整数，以字符串形式返回，且各不相同。请使用 ordId 关联订单，使用 billId 核对对应账单。WebSocket 成交频道（fills）不推送这些记录。
+- GET / 获取成交明细（近三天）
+- GET / 获取成交明细（近三个月）
 WebSocket 8443 端口下线
 最近更新：2026年10月22日
@@ -44,4 +67,13 @@ POST /api/v5/copytrade/create-sgl-link body { "orderId": "3556007031710728192",
 | 参数名 | 类型 | 描述
 | shortLink | String | 通用分享短链。接收方在 OKX App 中打开该链接后，下单面板将自动填入对应的订单参数。
+2026-12-22
+查看账户配置新增公司行动订单处理模式
+GET / 查看账户配置 新增返回参数 caOrdMode，用于查询当前账户的公司行动订单处理模式。
+| 参数名 | 类型 | 描述
+| caOrdMode | String | 公司行动订单处理模式
+relist：撤销未成交的限价单，待公司行动处理完成后，按调整后的价格和数量重新下单
+cancel_only：仅撤销未成交的限价单，不重新下单
+仅适用于交易系统处理的拆股和合股
+默认为 relist
 2026-12-16
 SBE 交易及私有数据

```
