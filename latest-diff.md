<!-- has_changes=true date=2026-12-08 -->
# Exchange API Changelog Diff

Generated: 2026-12-08 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147490 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [CHANGED] **OKX V5** (`okx`): 26 diff lines

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [OK] Bybit V5 (`bybit`): no change (102209 bytes)

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [FAIL] **Gate.io Spot WebSocket v4** (`gate-spot-ws`): HTTPError

- [FAIL] **Gate.io Futures WebSocket v4** (`gate-futures-ws`): HTTPError



## Changes

### OKX V5 (`okx`)
- Source: https://www.okx.com/docs-v5/log_zh/
- Raw: https://www.okx.com/docs-v5/log_zh/

```diff
diff --git a/changelogs/okx.txt b/changelogs/okx.txt
index c7c1da2..c3e2767 100644
--- a/changelogs/okx.txt
+++ b/changelogs/okx.txt
@@ -88,4 +88,21 @@ POST /api/v5/copytrade/create-sgl-link body { "orderId": "3556007031710728192",
 | 参数名 | 类型 | 描述
 | shortLink | String | 通用分享短链。接收方在 OKX App 中打开该链接后，下单面板将自动填入对应的订单参数。
+2026-12-07
+节点 API 更新（CPS）
+- 新增查询邀请关系接口，用于判断某个 UID 当前是否为您的直接被邀请人，返回 isInvitedByMe。
+直客列表
+获取直客列表的请求参数变更：
+| 参数 | 类型 | 变更
+| keyword | String | 已移除。包含 keyword 的请求将被拒绝。按 UID 精确查询请使用已有的 uid 参数；不支持按渠道名称搜索。
+| limit | String | 上限由 100 提高至 1000，默认值仍为 100。数值大于 1000 时将被拒绝。
+被邀请人详情
+GET /api/v5/affiliate/invitee/detail
+修改的返回字段：
+| 参数 | 类型 | 描述
+| affiliateCode | String | 被邀请人归属邀请渠道的名称。渠道名称不可用时回退为渠道 ID；被邀请人无归属渠道时返回 ""。
+请求参数表中未列出的参数将作为参数错误被拒绝。
+请求校验
+- 业绩概览、被邀请人详情、直客列表和邀请链接列表接口会拒绝请求参数表中未列出的参数。支持 begin 和 end 的接口要求两者成对传入，且不能与显式传入的非 custom 类型的 periodType 同时使用。
+- 上述数据查询接口按所选统计窗口结束时点校验激励模式；不支持时间窗口的接口按当前时点校验。邀请关系查询不受激励模式限制。
 2026-12-01
 获取风险保证金余额：返回近30天记录并新增 rebalance 类型

```
