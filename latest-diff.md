<!-- has_changes=true date=2026-12-13 -->
# Exchange API Changelog Diff

Generated: 2026-12-13 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147490 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (222630 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [OK] Bybit V5 (`bybit`): no change (102630 bytes)

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [CHANGED] **Gate.io Spot WebSocket v4** (`gate-spot-ws`): 22 diff lines

- [CHANGED] **Gate.io Futures WebSocket v4** (`gate-futures-ws`): 61 diff lines



## Changes

### Gate.io Spot WebSocket v4 (`gate-spot-ws`)
- Source: https://www.gate.io/docs/developers/apiv4/ws/zh_CN/
- Raw: https://www.gate.io/docs/developers/apiv4/ws/zh_CN/

```diff
diff --git a/changelogs/gate-spot-ws.txt b/changelogs/gate-spot-ws.txt
index b2e4693..311128b 100644
--- a/changelogs/gate-spot-ws.txt
+++ b/changelogs/gate-spot-ws.txt
@@ -27,4 +27,6 @@ TIP
 SDK 的源代码 在 gatews (opens new window) GitHub 仓库。
 # 变更历史
+2026-12-04
+- spot.order_place 的 rpi_taker_access 对 1.0 用户与 3.0 用户使用同一套规则。详见 RPI 流动性接入（Speed Bump）。
 2026-11-26
 - OMS 3.0 用户可在 spot.order_place 单笔、spot.order_cancel、spot.order_amend、spot.order_cancel_cp 的 payload.req_header 传入 X-Gate-Client-Send-Us 和 X-Gate-Timeout-Window-Us。详见 3.0 用户请求超时。
@@ -1688,4 +1690,5 @@ spot.order_place 批量、spot.order_cancel_ids、查单和订单列表不支持
 # RPI 流动性接入（Speed Bump）
 API 用户可在支持的普通单笔请求中传入 JSON 布尔值 rpi_taker_access: true，接受平台等待后获取本笔订单的 RPI（Retail Price Improvement）吃单资格。该参数不用于创建 RPI 挂单。
+1.0 用户与 3.0 用户都支持该字段，校验、等待和资格下发使用同一套规则。
 # 参数
 写在 spot.order_place 单笔请求的 payload.req_param 里。req_param 为数组时是批量下单，不处理该字段。
@@ -2250,3 +2253,3 @@ conn, _, err := websocket.DefaultDialer.Dial( "wss://api.gateio.ws/ws/v4/", http
 | »»label | String | 以字符串格式表示错误类型
 | »»message | String | 错误信息详情
-Last Updated: 11/26/2026, 4:00:54 PM
+Last Updated: 12/4/2026, 6:24:45 AM

```

### Gate.io Futures WebSocket v4 (`gate-futures-ws`)
- Source: https://www.gate.io/docs/developers/futures/ws/zh_CN/
- Raw: https://www.gate.io/docs/developers/futures/ws/zh_CN/

```diff
diff --git a/changelogs/gate-futures-ws.txt b/changelogs/gate-futures-ws.txt
index 4c7428c..4856794 100644
--- a/changelogs/gate-futures-ws.txt
+++ b/changelogs/gate-futures-ws.txt
@@ -34,4 +34,8 @@ package main import ( "crypto/hmac" "crypto/sha512" "crypto/tls" "encoding/hex"
 WebSocket 应用示例
 package main import ( "crypto/hmac" "crypto/sha512" "crypto/tls" "encoding/hex" "encoding/json" "fmt" "io" "net/http" "net/url" "time" "github.com/gorilla/websocket" ) type Msg struct { Time int64 `json:"time"` Channel string `json:"channel"` Event string `json:"event"` Payload []string `json:"payload"` Auth *Auth `json:"auth"` } type Auth struct { Method string `json:"method"` KEY string `json:"KEY"` SIGN string `json:"SIGN"` } const ( Key = "YOUR_API_KEY" Secret = "YOUR_API_SECRETY" ) func sign(channel, event string, t int64) string { message := fmt.Sprintf("channel=%s&event=%s&time=%d", channel, event, t) h2 := hmac.New(sha512.New, []byte(Secret)) io.WriteString(h2, message) return hex.EncodeToString(h2.Sum(nil)) } func (msg *Msg) sign() { signStr := sign(msg.Channel, msg.Event, msg.Time) msg.Auth = &Auth{ Method: "api_key", KEY: Key, SIGN: signStr, } } func (msg *Msg) send(c *websocket.Conn) error { msgByte, err := json.Marshal(msg) if err != nil { return err } return c.WriteMessage(websocket.TextMessage, msgByte) } func NewMsg(channel, event string, t int64, payload []string) *Msg { return &Msg{ Time: t, Channel: channel, Event: event, Payload: payload, } } func main() { u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"} websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true} c, _, err := websocket.DefaultDialer.Dial(u.String(), http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}}) if err != nil { panic(err) } c.SetPingHandler(nil) // read msg go func() { for { _, message, err := c.ReadMessage() if err != nil { c.Close() panic(err) } fmt.Printf("recv: %s\n", message) } }() t := time.Now().Unix() pingMsg := NewMsg("futures.ping", "", t, []string{}) err = pingMsg.send(c) if err != nil { panic(err) } // subscribe order book orderBookMsg := NewMsg("futures.order_book", "subscribe", t, []string{"BTC_USDT"}) err = orderBookMsg.send(c) if err != nil { panic(err) } // subscribe positions positionsMsg := NewMsg("futures.positions", "subscribe", t, []string{"USERID", "BTC_USDT"}) positionsMsg.sign() err = positionsMsg.send(c) if err != nil { panic(err) } select {} }
+2026-12-04
+- futures.order_place 的 rpi_taker_access 对 1.0 用户与 3.0 用户使用同一套规则。详见 RPI 流动性接入（Speed Bump）。
+- futures.balances 的 JSON 推送增加 contract，表示这笔账单对应的合约市场。没有合约市场，或值为空、- 时不输出。PB 和 SBE 没有该字段。
+- 模拟盘 futures.orders 的 SBE 增加 updateId64。这是兼容升级，不是破坏性升级：schema version 1 的解码器仍能解开同一条订单帧。正式环境仍是 schema version 1，没有该字段。详见 模拟盘 futures.orders 的 updateId64。
 2026-11-26
 - 请求 Header timeUnit: microsecond 可追加微秒字段，URL Query timeUnit=microsecond 同样生效。公有通道对所有连接生效，私有通道仅 OMS 3.0 生效。详见 微秒时间戳。
@@ -277,4 +281,11 @@ package main import ( "crypto/hmac" "crypto/sha512" "encoding/hex" "encoding/jso
   - 传入不合法的sbe_schema_id在连接之后会返回系统通知，并将sbe_schema_id调整为最新的schema版本
   - 传入旧版本的sbe_schema_id在连接之后会返回系统通知，提醒更新新版本的SBE schema，依旧使用客户端指定的旧版本schema
+# 模拟盘 futures.orders 的 updateId64
+模拟盘 futures.orders 使用 gate_fex_ws_testnet_latest.xml (opens new window)。该 schema 为 version 2，semanticVersion 为 1.1.0，在结果组末尾追加 updateId64。这是兼容升级，不是破坏性升级。schema version 1 的解码器仍能解开同一条订单帧。正式环境 gate_fex_ws_latest.xml (opens new window) 仍是 schema version 1，没有该字段。
+- schema id 仍为 1，templateId 仍为 10。只有订单帧的消息头 version 为 2，其他通道仍是 1。
+- updateId64 是字段 31，类型 int64，sinceVersion 为 2，写在 user 之后。完整 update_id 写在这里。
+- 原 updateId（字段 10，int8）保留。超出 -128 到 127 时仍夹到边界。
+- 用 schema version 1 的解码器解 version 为 2 的订单帧时，会跳过这 8 个字节，后面的字符串仍对齐。
+- JSON 和 PB 的 update_id 不变，仍是完整整数。
 无效的sbe_schema_id的系统通知
 { "time": 1770600979, "time_ms": 1770600979609, "channel": "futures.system", "event": "update", "result": { "type": "invalid_sbe_schema_id", "msg": "Your sbe_schema_id '011' does not exist, it has been adjusted to the default sbe_schema_id '1'." } }
@@ -2023,14 +2034,15 @@ subscribe
 | user id | String | 是 | 用户 ID
 # 余额更新推送
-{ "channel": "futures.balances", "event": "update", "time": 1541505434, "time_ms": 1541505434123, "result": [ { "balance": 9.998739899488, "change": -0.000002074115, "text": "BTC_USDT:3914424", "time": 1547199246, "time_ms": 1547199246123, "type": "fee", "user": "211xxx", "currency": "btc" } ] }
+{ "channel": "futures.balances", "event": "update", "time": 1541505434, "time_ms": 1541505434123, "result": [ { "balance": 9.998739899488, "change": -0.000002074115, "text": "BTC_USDT:3914424", "time": 1547199246, "time_ms": 1547199246123, "type": "fee", "user": "211xxx", "currency": "btc", "contract": "BTC_USDT" } ] }
 OMS 3.0 连接在请求 Header timeUnit: microsecond 开启后，在原有字段之外追加微秒字段。
 futures.balances
 from websocket import create_connection ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
-{ "channel": "futures.balances", "event": "update", "time": 1541505434, "time_ms": 1541505434123, "time_us": 1541505434123456, "result": [ { "balance": 9.998739899488, "change": -2.074115e-06, "text": "BTC_USDT:3914424", "time": 1547199246, "time_ms": 1547199246123, "time_us": 1547199246123000, "type": "fee", "user": "211xxx", "currency": "btc" } ] }
+{ "channel": "futures.balances", "event": "update", "time": 1541505434, "time_ms": 1541505434123, "time_us": 1541505434123456, "result": [ { "balance": 9.998739899488, "change": -2.074115e-06, "text": "BTC_USDT:3914424", "time": 1547199246, "time_ms": 1547199246123, "time_us": 1547199246123000, "type": "fee", "user": "211xxx", "currency": "btc", "contract": "BTC_USDT" } ] }
 OMS 3.0 连接在请求 Header timeUnit: microsecond 开启后，在原有字段之外追加微秒字段。
 futures.balances
 conn, _, err := websocket.DefaultDialer.Dial( "wss://fx-ws.gateio.ws/v4/ws/usdt", http.Header{"timeUnit": []string{"microsecond"}}, )
-{ "channel": "futures.balances", "event": "update", "time": 1541505434, "time_ms": 1541505434123, "time_us": 1541505434123456, "result": [ { "balance": 9.998739899488, "change": -2.074115e-06, "text": "BTC_USDT:3914424", "time": 1547199246, "time_ms": 1547199246123, "time_us": 1547199246123000, "type": "fee", "user": "211xxx", "currency": "btc" } ] }
+{ "channel": "futures.balances", "event": "update", "time": 1541505434, "time_ms": 1541505434123, "time_us": 1541505434123456, "result": [ { "balance": 9.998739899488, "change": -2.074115e-06, "text": "BTC_USDT:3914424", "time": 1547199246, "time_ms": 1547199246123, "time_us": 1547199246123000, "type": "fee", "user": "211xxx", "currency": "btc", "contract": "BTC_USDT" } ] }
 通知余额更新信息
+JSON 推送可带 contract。PB 与 SBE 不包含该字段。
 # 推送参数
 - channel
@@ -2062,4 +2074,5 @@ update
 | user | String | 用户 ID
 | currency | String | 币种
+| contract | String | 这笔账单对应的合约市场。没有合约市场，或值为空、- 时不输出。仅 JSON
 # 取消订阅
 代码示例
@@ -2534,4 +2547,5 @@ WebSocket api 操作认证使用与 Gate APIv4 API 相同的签名计算方法
 # RPI 流动性接入（Speed Bump）
 API 用户可在支持的普通单笔请求中传入 JSON 布尔值 rpi_taker_access: true，接受平台等待后获取本笔订单的 RPI（Retail Price Improvement）吃单资格。该参数不用于创建 RPI 挂单。
+1.0 用户与 3.0 用户都支持该字段，校验、等待和资格下发使用同一套规则。
 # 参数
 写在 futures.order_place 的 payload.req_param 里。
@@ -3129,3 +3143,3 @@ conn, _, err := websocket.DefaultDialer.Dial( "wss://fx-ws.gateio.ws/v4/ws/usdt"
 | »»label | String | 错误类型
 | »»message | String | 详细错误信息
-Last Updated: 11/26/2026, 4:00:54 PM
+Last Updated: 12/4/2026, 6:24:45 AM

```
