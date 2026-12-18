<!-- has_changes=true date=2026-12-18 -->
# Exchange API Changelog Diff

Generated: 2026-12-18 (Asia/Shanghai)

## Summary

- [OK] Binance Spot (`binance-spot`): no change (147490 bytes)

- [OK] Binance Derivatives (USDS-M / Coin-M / Options) (`binance-derivatives`): no change (1 bytes)

- [OK] OKX V5 (`okx`): no change (222517 bytes)

- [OK] Bitget (Spot + Futures) (`bitget`): no change (3488 bytes)

- [CHANGED] **Bybit V5** (`bybit`): 55 diff lines

- [OK] KuCoin (Spot + Futures) (`kucoin`): no change (46888 bytes)

- [OK] Gate.io Spot WebSocket v4 (`gate-spot-ws`): no change (259334 bytes)

- [OK] Gate.io Futures WebSocket v4 (`gate-futures-ws`): no change (313552 bytes)



## Changes

### Bybit V5 (`bybit`)
- Source: https://bybit-exchange.github.io/docs/changelog/v5
- Raw: https://bybit-exchange.github.io/docs/changelog/v5

```diff
diff --git a/changelogs/bybit.txt b/changelogs/bybit.txt
index d48c75c..dc6994e 100644
--- a/changelogs/bybit.txt
+++ b/changelogs/bybit.txt
@@ -1,2 +1,50 @@
+2026-12-18​
+REST API​
+- Create or Update Normal Loan Position [NEW]
+  - Add POST /v5/crypto-loan-common/loan-position to create a normal loan position with mode=0 or update an existing position's alias. An empty positionId is invalid; an empty alias clears the alias.
+- Get Normal Loan Position List [NEW]
+  - Add GET /v5/crypto-loan-common/loan-position-list to query active normal positions, including positions with zero LTV. Omit positionId or pass an empty string to query all active normal positions.
+- Get Supply Position [NEW]
+  - Add GET /v5/crypto-loan-common/supply-position to query supply assets aggregated by currency and the total supply value in USD.
+- Adjust Collateral Amount [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Obtain Max Loan Amount [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Get Max. Allowed Collateral Reduction Amount [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Get Crypto Loan Position [UPDATE]
+  - Add optional query parameter positionId, defaulting to the normal position (1) when omitted or empty.
+  - Add response fields alias, marginCallLTV, delayedLiqLTV, liqLTV, delayedLiqTime, and eMode.
+- Get Collateral Adjustment History [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to query all normal and E-Mode positions. Each response item includes its own positionId.
+- Borrow (Fixed Loan) [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Repay (Fixed Loan) [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Collateral Repayment (Fixed Loan) [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Get Borrow Contract Info [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to query all normal and E-Mode positions. Each contract includes its own positionId.
+  - Clarify contract field descriptions and pagination: nextPageCursor is empty for an exact orderId query or an empty result.
+- Get Borrow Order Info [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to query all normal and E-Mode positions. Each order includes its own positionId.
+- Get Repayment History (Fixed Loan) [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to query all normal and E-Mode positions. Add positionId to each repayment order and its contract-level details items.
+  - Clarify repayment amounts, statuses, and types. nextPageCursor is the last returned repayment order ID; it is empty for an exact repayId query or an empty result.
+- Borrow (Flexible Loan) [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Repay (Flexible Loan) [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Collateral Repayment (Flexible Loan) [UPDATE]
+  - Add optional request parameter positionId. Omit it or pass an empty string to use the default normal position (1).
+- Get Borrowing History (Flexible Loan) [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to query all normal and E-Mode positions. Each response item includes its own positionId.
+- Get Flexible Loans [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to query all normal and E-Mode positions. Each response item includes its own positionId.
+- Get Repayment History (Flexible Loan) [UPDATE]
+  - Add optional query parameter positionId. Omit it or pass an empty string to query all normal and E-Mode positions. Each response item includes its own positionId.
+- Error Codes [UPDATE]
+  - Add 148050: normal loan position limit reached; 148051: additional positions unavailable for the account; 148052: account site does not match request site; 148053: collateral already used in another loan position.
+  - 148052 applies to position creation/update, fixed and flexible borrowing, and Supply. 148053 applies to collateral adjustment, fixed and flexible borrowing, and Renew.
 2026-12-17​
 REST API​

```
