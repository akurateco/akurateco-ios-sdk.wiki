This page describes the Akurateco iOS SDK GET_TRANS_STATUS Adapter.

## Overview

Gets order status from Payment Platform.

![](https://github.com/akurateco/akurateco-ios-sdk/blob/main/media/get-trans-status.gif)

## GET_TRANS_STATUS

1. The GET_TRANS_STATUS Adapter operation method based on the cardholder data:

```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [AkuratecoGetTransactionStatusCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             callback: @escaping AkuratecoGetTransactionStatusCallback) -> URLSessionDataTask
```

2. The GET_TRANS_STATUS Adapter operation method based on the hash data:

```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [AkuratecoGetTransactionStatusCallback].
 */
func execute(transactionId: String,
             hash: String,
             callback: @escaping AkuratecoGetTransactionStatusCallback) -> URLSessionDataTask
```
 
3. The `AkuratecoGetTransactionStatusCallback` results:

| Result | Description |
|-|-|
| `AkuratecoGetTransactionStatusResult.success` | success result. |

#### [Go to GET_TRANS_DETAILS](https://github.com/akurateco/akurateco-ios-sdk/wiki/GET_TRANS_DETAILS)