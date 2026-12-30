<!-- has_changes=true date=2026-12-30 -->
# Exchange API Changelog Diff

Generated: 2026-12-30 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147849 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (223662 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 12 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (51127 bytes)

- [CHANGED] **Gate.io Spot WebSocket v4** (`gate-spot-ws`): 84 diff lines

- [CHANGED] **Gate.io Futures WebSocket v4** (`gate-futures-ws`): 115 diff lines



## Changes

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index 660161d..73bca5d 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -8,4 +8,7 @@ REST API​
   - Add response field details.taxMarkupEarning: amount collected for tax remittance (Options only).
   - Clarify that details.earning already includes taxMarkupEarning. Do not add it again.
+Websocket API​
+- Execution [UPDATE]
+  - Add response field optionTaxMarkupFee: option execution tax markup fee amount as a decimal string. Valid only for category=option; a zero amount is returned as "0".
 2026-12-24​
 REST API​

```

### Gate.io Spot WebSocket v4 (`gate-spot-ws`)
- Source: https://www.gate.io/docs/developers/apiv4/ws/zh_CN/
- Raw: https://www.gate.io/docs/developers/apiv4/ws/zh_CN/

```diff
diff --git a/changelogs/gate-spot-ws.txt b/changelogs/gate-spot-ws.txt
index 311128b..5b9c042 100644
--- a/changelogs/gate-spot-ws.txt
+++ b/changelogs/gate-spot-ws.txt
@@ -27,4 +27,6 @@ TIP
 SDK 的源代码 在 gatews (opens new window) GitHub 仓库。
 # 变更历史
+2026-12-29
+- 新增公开频道 Rpi 最佳买卖价（spot.rpi_bbo）的订阅与推送说明。
 2026-12-04
 - spot.order_place 的 rpi_taker_access 对 1.0 用户与 3.0 用户使用同一套规则。详见 RPI 流动性接入（Speed Bump）。
@@ -148,5 +150,5 @@ URL 示例：wss://api.gateio.ws/ws/v4/?timeUnit=microsecond
 | 通道 | 保留 | 新增
 | spot.trades、spot.trades_v2 | create_time、create_time_ms | create_time_us。create_time_ms 带小数时按小数换算，原字符串不变
-| spot.order_book、spot.rpi_order_book、spot.order_book_update、spot.obu、spot.rpi_obu、spot.book_ticker、spot.tickers | t（毫秒） | t_us
+| spot.order_book、spot.rpi_order_book、spot.order_book_update、spot.obu、spot.rpi_obu、spot.book_ticker、spot.rpi_bbo、spot.tickers | t（毫秒） | t_us
 | spot.candlesticks | t（秒，字符串） | t_us。t 仍是字符串
 各通道的微秒示例写在对应频道的推送说明中。
@@ -228,4 +230,5 @@ WebSocket 认证使用与 Gate APIv4 API 相同的签名计算方法，即: HexE
 | spot.order_book_update | 5 | orderBookUpdate | 订单簿增量更新
 | spot.book_ticker | 1 | bbo | 最优买卖价（BBO）
+| spot.rpi_bbo | 1 | bbo | Rpi 最佳买卖价
 | spot.obu | 3 | obu | 订单簿增量（OBU）
 | spot.rpi_obu | 3 | obu | RPI 订单簿增量（OBU）
@@ -513,4 +516,6 @@ conn, _, err := websocket.DefaultDialer.Dial( "wss://api.gateio.ws/ws/v4/", http
 - spot.book_ticker
 及时推送订阅货币对的最优卖/买（ask/bid）单。
+- spot.rpi_bbo
+Rpi 最佳买卖价 频道推送 RPI 订单簿的买一价、卖一价和对应数量。
 - spot.order_book_update
 定时推送 深度增量更新数据，可用于维护本地深度。
@@ -907,4 +912,47 @@ spot.rpi_obu
 - event
 unsubscribe
+# Rpi 最佳买卖价
+spot.rpi_bbo
+推送 RPI 订单簿的买一价、卖一价和对应数量。本频道是公开频道。
+报价可能与 spot.book_ticker 不同。
+更新速度: JSON 通常为 10ms，SBE 通常为 200µs。
+丢弃策略: 同一交易对在一个推送周期内有多次更新时，只推送最后一条报价，丢弃中间更新。没有新报价时不重复推送。更新 ID u 可能不连续。
+SBE 复用 bbo 模板（templateId=1），帧里的 channel 为 spot.rpi_bbo。
+# 客户端订阅
+代码示例：
+import time import json # pip install websocket_client from websocket import create_connection ws = create_connection("wss://api.gateio.ws/ws/v4/") ws.send(json.dumps({ "time": int(time.time()), "channel": "spot.rpi_bbo", "event": "subscribe", # "unsubscribe" for unsubscription "payload": ["BTC_USDT", "ETH_USDT"] })) print(ws.recv())
+代码示例：
+import time import json # pip install websocket_client from websocket import create_connection ws = create_connection("wss://api.gateio.ws/ws/v4/", header={"timeUnit": "microsecond"}) ws.send(json.dumps({ "time": int(time.time()), "channel": "spot.rpi_bbo", "event": "subscribe", # "unsubscribe" for unsubscription "payload": ["BTC_USDT", "ETH_USDT"] })) print(ws.recv())
+代码示例：
+package main import ( "encoding/json" "fmt" "log" "time" "github.com/gorilla/websocket" ) func main() { url := "wss://api.gateio.ws/ws/v4/" conn, _, err := websocket.DefaultDialer.Dial(url, nil) if err != nil { log.Fatal("dial error:", err) } defer conn.Close() subscribe := map[string]interface{}{ "time": time.Now().Unix(), "channel": "spot.rpi_bbo", "event": "subscribe", "payload": []string{"BTC_USDT", "ETH_USDT"}, } msg, err := json.Marshal(subscribe) if err != nil { log.Fatal("json marshal error:", err) } err = conn.WriteMessage(websocket.TextMessage, msg) if err != nil { log.Fatal("write message error:", err) } _, message, err := conn.ReadMessage() if err != nil { log.Fatal("read message error:", err) } fmt.Println(string(message)) }
+代码示例：
+package main import ( "encoding/json" "fmt" "log" "net/http" "time" "github.com/gorilla/websocket" ) func main() { url := "wss://api.gateio.ws/ws/v4/" conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}}) if err != nil { log.Fatal("dial error:", err) } defer conn.Close() subscribe := map[string]interface{}{ "time": time.Now().Unix(), "channel": "spot.rpi_bbo", "event": "subscribe", "payload": []string{"BTC_USDT", "ETH_USDT"}, } msg, err := json.Marshal(subscribe) if err != nil { log.Fatal("json marshal error:", err) } err = conn.WriteMessage(websocket.TextMessage, msg) if err != nil { log.Fatal("write message error:", err) } _, message, err := conn.ReadMessage() if err != nil { log.Fatal("read message error:", err) } fmt.Println(string(message)) }
+订阅参数格式:
+| 字段 | 类型 | 必选 | 描述
+| payload | Array[String] | 是 | 交易货币对列表
+取消订阅使用相同的 payload，event 改为 unsubscribe。
+# 服务端推送
+通知示例：
+{ "time": 1780000000, "time_ms": 1780000000126, "channel": "spot.rpi_bbo", "event": "update", "result": { "t": 1780000000123, "u": 48733182, "s": "BTC_USDT", "b": "96500.10", "B": "0.125", "a": "96500.20", "A": "0.340" } }
+请求 Header timeUnit: microsecond 开启后，在原有字段之外追加微秒字段。
+spot.rpi_bbo
+from websocket import create_connection ws = create_connection("wss://api.gateio.ws/ws/v4/", header={"timeUnit": "microsecond"})
+{ "time": 1780000000, "time_ms": 1780000000126, "time_us": 1780000000126789, "channel": "spot.rpi_bbo", "event": "update", "result": { "t": 1780000000123, "t_us": 1780000000123456, "u": 48733182, "s": "BTC_USDT", "b": "96500.10", "B": "0.125", "a": "96500.20", "A": "0.340" } }
+请求 Header timeUnit: microsecond 开启后，在原有字段之外追加微秒字段。
+spot.rpi_bbo
+conn, _, err := websocket.DefaultDialer.Dial( "wss://api.gateio.ws/ws/v4/", http.Header{"timeUnit": []string{"microsecond"}}, )
+{ "time": 1780000000, "time_ms": 1780000000126, "time_us": 1780000000126789, "channel": "spot.rpi_bbo", "event": "update", "result": { "t": 1780000000123, "t_us": 1780000000123456, "u": 48733182, "s": "BTC_USDT", "b": "96500.10", "B": "0.125", "a": "96500.20", "A": "0.340" } }
+通知结果格式：
+| 字段 | 类型 | 描述
+| result | Object | RPI 订单簿最佳买卖价
+| » t | Integer | 深度更新毫秒时间戳
+| » t_us | Integer | 同 t 字段，微秒精度
+| » u | Integer | 深度更新 ID
+| » s | String | 货币对
+| » b | String | 最优买单价
+| » B | String | 最优买单数量
+| » a | String | 最优卖单价
+| » A | String | 最优卖单数量
+数量以基础币种计。例如，BTC_USDT 的价格单位是 USDT，数量单位是 BTC。价格和数量均为十进制字符串。
 # 订单频道
 spot.orders
@@ -2253,3 +2301,3 @@ conn, _, err := websocket.DefaultDialer.Dial( "wss://api.gateio.ws/ws/v4/", http
 | »»label | String | 以字符串格式表示错误类型
 | »»message | String | 错误信息详情
-Last Updated: 12/4/2026, 6:24:45 AM
+Last Updated: 12/29/2026, 11:23:05 AM

```

### Gate.io Futures WebSocket v4 (`gate-futures-ws`)
- Source: https://www.gate.io/docs/developers/futures/ws/zh_CN/
- Raw: https://www.gate.io/docs/developers/futures/ws/zh_CN/

```diff
diff --git a/changelogs/gate-futures-ws.txt b/changelogs/gate-futures-ws.txt
index 4856794..030b9d8 100644
--- a/changelogs/gate-futures-ws.txt
+++ b/changelogs/gate-futures-ws.txt
@@ -34,4 +34,6 @@ package main import ( "crypto/hmac" "crypto/sha512" "crypto/tls" "encoding/hex"
 WebSocket 应用示例
 package main import ( "crypto/hmac" "crypto/sha512" "crypto/tls" "encoding/hex" "encoding/json" "fmt" "io" "net/http" "net/url" "time" "github.com/gorilla/websocket" ) type Msg struct { Time int64 `json:"time"` Channel string `json:"channel"` Event string `json:"event"` Payload []string `json:"payload"` Auth *Auth `json:"auth"` } type Auth struct { Method string `json:"method"` KEY string `json:"KEY"` SIGN string `json:"SIGN"` } const ( Key = "YOUR_API_KEY" Secret = "YOUR_API_SECRETY" ) func sign(channel, event string, t int64) string { message := fmt.Sprintf("channel=%s&event=%s&time=%d", channel, event, t) h2 := hmac.New(sha512.New, []byte(Secret)) io.WriteString(h2, message) return hex.EncodeToString(h2.Sum(nil)) } func (msg *Msg) sign() { signStr := sign(msg.Channel, msg.Event, msg.Time) msg.Auth = &Auth{ Method: "api_key", KEY: Key, SIGN: signStr, } } func (msg *Msg) send(c *websocket.Conn) error { msgByte, err := json.Marshal(msg) if err != nil { return err } return c.WriteMessage(websocket.TextMessage, msgByte) } func NewMsg(channel, event string, t int64, payload []string) *Msg { return &Msg{ Time: t, Channel: channel, Event: event, Payload: payload, } } func main() { u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"} websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true} c, _, err := websocket.DefaultDialer.Dial(u.String(), http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}}) if err != nil { panic(err) } c.SetPingHandler(nil) // read msg go func() { for { _, message, err := c.ReadMessage() if err != nil { c.Close() panic(err) } fmt.Printf("recv: %s\n", message) } }() t := time.Now().Unix() pingMsg := NewMsg("futures.ping", "", t, []string{}) err = pingMsg.send(c) if err != nil { panic(err) } // subscribe order book orderBookMsg := NewMsg("futures.order_book", "subscribe", t, []string{"BTC_USDT"}) err = orderBookMsg.send(c) if err != nil { panic(err) } // subscribe positions positionsMsg := NewMsg("futures.positions", "subscribe", t, []string{"USERID", "BTC_USDT"}) positionsMsg.sign() err = positionsMsg.send(c) if err != nil { panic(err) } select {} }
+2026-12-29
+- 新增公开频道 Rpi 最佳买卖价（futures.rpi_bbo）的订阅与推送说明。
 2026-12-04
 - futures.order_place 的 rpi_taker_access 对 1.0 用户与 3.0 用户使用同一套规则。详见 RPI 流动性接入（Speed Bump）。
@@ -228,5 +230,5 @@ URL 示例：wss://fx-ws.gateio.ws/v4/ws/usdt?timeUnit=microsecond
 | 通道 | 保留 | 新增
 | futures.trades | create_time、create_time_ms | create_time_us
-| futures.order_book、futures.order_book_update、futures.obu、futures.rpi_order_book、futures.rpi_obu、futures.book_ticker | t（毫秒） | t_us
+| futures.order_book、futures.order_book_update、futures.obu、futures.rpi_order_book、futures.rpi_obu、futures.book_ticker、futures.rpi_bbo | t（毫秒） | t_us
 | futures.tickers | t（毫秒） | t_us
 | futures.candlesticks | t（秒） | t_us
@@ -309,4 +311,5 @@ package main import ( "crypto/hmac" "crypto/sha512" "encoding/hex" "encoding/jso
 | futures.order_book_update | 订单簿增量更新
 | futures.book_ticker | 最优买卖（BBO）
+| futures.rpi_bbo | Rpi 最佳买卖价
 | futures.obu | 订单簿增量（OBU）
 | futures.rpi_obu | RPI 订单簿增量（OBU）
@@ -580,4 +583,6 @@ RPI 全量频道，定期使用all推送有限级别订单簿。价格合并精
 - futures.book_ticker
 实时推送最佳买价和卖价.
+- futures.rpi_bbo
+Rpi 最佳买卖价 频道推送 RPI 订单簿的买一价、卖一价和对应数量。
 - futures.order_book_update
 以指定的更新频率向用户订单簿推送订单簿的更新内容.
@@ -1126,4 +1131,78 @@ futures.rpi_obu
 - event
 unsubscribe
+# Rpi 最佳买卖价
+futures.rpi_bbo
+推送 RPI 订单簿的买一价、卖一价和对应数量。本频道是公开频道。
+报价可能与 futures.book_ticker 不同。
+更新速度: JSON 和 PB 通常为 10ms，SBE 通常为 200µs。距上次推送已满一个周期时，新报价立即推送。
+丢弃策略: 同一合约只保留最新一条待推送的报价，丢弃中间更新。更新 ID u 小于或等于该合约已收到的最大更新 ID 时，丢弃该条报价。没有新报价时不重复推送，u 可能不连续。
+SBE 复用 bbo 模板（templateId=1），帧里的 channel 为 futures.rpi_bbo。SBE 仅推送双边报价。
+PB v1 使用 WsEnvelope 的 rpi_bbo 字段（编号 108），消息类型为 BookTicker。单边报价时，缺失一侧的价格和数量尾数不发送。
+# Rpi 最佳买卖价订阅
+代码示例
+import time import json # pip install websocket_client from websocket import create_connection ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt") ws.send(json.dumps({ "time": int(time.time()), "id": 1001, "channel": "futures.rpi_bbo", "event": "subscribe", "payload": ["BTC_USDT", "ETH_USDT"] })) print(ws.recv())
+代码示例
+import time import json # pip install websocket_client from websocket import create_connection ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond", "X-Gate-Size-Decimal": "1"}) ws.send(json.dumps({ "time": int(time.time()), "id": 1001, "channel": "futures.rpi_bbo", "event": "subscribe", "payload": ["BTC_USDT", "ETH_USDT"] })) print(ws.recv())
+代码示例
+package main import ( "encoding/json" "fmt" "log" "time" "github.com/gorilla/websocket" ) func main() { url := "wss://fx-ws.gateio.ws/v4/ws/usdt" conn, _, err := websocket.DefaultDialer.Dial(url, nil) if err != nil { log.Fatal("dial error:", err) } defer conn.Close() subscribe := map[string]interface{}{ "time": time.Now().Unix(), "id": 1001, "channel": "futures.rpi_bbo", "event": "subscribe", "payload": []string{"BTC_USDT", "ETH_USDT"}, } msg, err := json.Marshal(subscribe) if err != nil { log.Fatal("json marshal error:", err) } err = conn.WriteMessage(websocket.TextMessage, msg) if err != nil { log.Fatal("write message error:", err) } _, message, err := conn.ReadMessage() if err != nil { log.Fatal("read message error:", err) } fmt.Println(string(message)) }
+代码示例
+package main import ( "encoding/json" "fmt" "log" "net/http" "time" "github.com/gorilla/websocket" ) func main() { url := "wss://fx-ws.gateio.ws/v4/ws/usdt" conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}}) if err != nil { log.Fatal("dial error:", err) } defer conn.Close() subscribe := map[string]interface{}{ "time": time.Now().Unix(), "id": 1001, "channel": "futures.rpi_bbo", "event": "subscribe", "payload": []string{"BTC_USDT", "ETH_USDT"}, } msg, err := json.Marshal(subscribe) if err != nil { log.Fatal("json marshal error:", err) } err = conn.WriteMessage(websocket.TextMessage, msg) if err != nil { log.Fatal("write message error:", err) } _, message, err := conn.ReadMessage() if err != nil { log.Fatal("read message error:", err) } fmt.Println(string(message)) }
+上面的命令返回 JSON 结构如下:
+{ "time": 1780000000, "time_ms": 1780000000050, "id": 1001, "channel": "futures.rpi_bbo", "event": "subscribe", "payload": ["BTC_USDT", "ETH_USDT"], "result": { "status": "success" } }
+订阅 Rpi 最佳买卖价
+# 请求参数
+- channel
+futures.rpi_bbo
+- event
+subscribe
+- params
+| 名称 | 类型 | 必选 | 描述
+| payload | Array[String] | 是 | 合约名称列表
+# Rpi 最佳买卖价的推送
+{ "time": 1780000000, "time_ms": 1780000000126, "channel": "futures.rpi_bbo", "event": "update", "result": { "t": 1780000000123, "u": 48733182, "s": "BTC_USDT", "b": "96500.10", "B": 17, "a": "96500.20", "A": 23 } }
+请求 Header timeUnit: microsecond 开启后，在原有字段之外追加微秒字段。
+futures.rpi_bbo
+from websocket import create_connection ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond", "X-Gate-Size-Decimal": "1"})
+{ "time": 1780000000, "time_ms": 1780000000126, "time_us": 1780000000126789, "channel": "futures.rpi_bbo", "event": "update", "result": { "t": 1780000000123, "t_us": 1780000000123456, "u": 48733182, "s": "BTC_USDT", "b": "96500.10", "B": "17.25", "a": "96500.20", "A": "23.875" } }
+请求 Header timeUnit: microsecond 开启后，在原有字段之外追加微秒字段。
+futures.rpi_bbo
+conn, _, err := websocket.DefaultDialer.Dial( "wss://fx-ws.gateio.ws/v4/ws/usdt", http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}}, )
+{ "time": 1780000000, "time_ms": 1780000000126, "time_us": 1780000000126789, "channel": "futures.rpi_bbo", "event": "update", "result": { "t": 1780000000123, "t_us": 1780000000123456, "u": 48733182, "s": "BTC_USDT", "b": "96500.10", "B": "17.25", "a": "96500.20", "A": "23.875" } }
+Rpi 最佳买卖价的推送
+# 推送参数
+- channel
+futures.rpi_bbo
+- event
+update
+- params
+| 名称 | 类型 | 描述
+| result | object | RPI 订单簿最佳买卖价
+| »t | Integer | 最佳买卖价行情生成的时间戳（以毫秒为单位）
+| »t_us | Integer | 同 t 字段，微秒精度
+| »u | Integer | 深度更新 ID
+| »s | String | 合约名称
+| »b | String | 最佳买方的价格
+| »B | String/Integer | 最佳买方的数量
+| »a | String | 最佳卖方的价格
+| »A | String/Integer | 最佳卖方的数量
+数量单位为张。默认情况下，B 和 A 为整数，小数部分会被截去。要保留小数，请在握手时设置 X-Gate-Size-Decimal: 1，此时数量为十进制字符串。
+只有单边报价时，缺失一侧的价格为 ""。默认模式省略该侧数量字段，开启小数模式后该字段为 ""。
+# Rpi 最佳买卖价的取消订阅
+代码示例
+ws.send(json.dumps({ "time": int(time.time()), "id": 1002, "channel": "futures.rpi_bbo", "event": "unsubscribe", "payload": ["BTC_USDT"] })) print(ws.recv())
+代码示例
+ws.send(json.dumps({ "time": int(time.time()), "id": 1002, "channel": "futures.rpi_bbo", "event": "unsubscribe", "payload": ["BTC_USDT"] })) print(ws.recv())
+代码示例
+err = conn.WriteJSON(map[string]interface{}{ "time": time.Now().Unix(), "id": 1002, "channel": "futures.rpi_bbo", "event": "unsubscribe", "payload": []string{"BTC_USDT"}, }) if err != nil { log.Fatal("write message error:", err) }
+代码示例
+err = conn.WriteJSON(map[string]interface{}{ "time": time.Now().Unix(), "id": 1002, "channel": "futures.rpi_bbo", "event": "unsubscribe", "payload": []string{"BTC_USDT"}, }) if err != nil { log.Fatal("write message error:", err) }
+取消订阅指定合约的 Rpi 最佳买卖价
+# 请求参数
+- channel
+futures.rpi_bbo
+- event
+unsubscribe
+- params
+在原连接上发送请求，payload 为要取消订阅的合约名称列表。
 # K 线频道
 提供一种访问 K 线信息的方法.
@@ -3143,3 +3222,3 @@ conn, _, err := websocket.DefaultDialer.Dial( "wss://fx-ws.gateio.ws/v4/ws/usdt"
 | »»label | String | 错误类型
 | »»message | String | 详细错误信息
-Last Updated: 12/4/2026, 6:24:45 AM
+Last Updated: 12/29/2026, 11:23:05 AM

```
