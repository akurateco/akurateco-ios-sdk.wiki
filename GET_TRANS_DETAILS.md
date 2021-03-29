This page describes the Akurateco iOS SDK GET_TRANS_DETAILS Adapter.

## Overview

Gets all history of transactions by the order.

![](https://github.com/akurateco/akurateco-ios-sdk/blob/main/media/get-trans-details.gif)

## GET_TRANS_DETAILS

1. The GET_TRANS_DETAILS Adapter operation method based on the cardholder data:

```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [AkuratecoGetTransactionDetailsCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             callback: @escaping AkuratecoGetTransactionDetailsCallback) -> URLSessionDataTask
```

2. The GET_TRANS_DETAILS Adapter operation method based on the hash data:

```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [AkuratecoGetTransactionDetailsCallback].
 */
func execute(transactionId: String,
             hash: String,
             callback: @escaping AkuratecoGetTransactionDetailsCallback) -> URLSessionDataTask
```
 
3. The `AkuratecoGetTransactionDetailsCallback` results:

| Result | Description |
|-|-|
| `AkuratecoGetTransactionDetailsResult.success` | success result. |

#### [Go to RECURRING_SALE](https://github.com/akurateco/akurateco-ios-sdk/wiki/RECURRING_SALE)