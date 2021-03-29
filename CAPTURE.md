This page describes the Akurateco iOS SDK CAPTURE Adapter.

## Overview

CAPTURE request is used to submit previously authorized transaction (created by SALE request with parameter auth = Y).

Hold funds will be transferred to Merchants account. 

![](https://github.com/akurateco/akurateco-ios-sdk/blob/main/media/capture.gif)

## CAPTURE

1. The CAPTURE Adapter operation method based on the cardholder data:

```swift
/// Executes the *AkuratecoCaptureService.capture* request.
/// - Parameters:
///   - transactionId: transaction ID in the Payment Platform. UUID format value.
///   - payerEmail: customer’s email. String up to 256 characters.
///   - cardNumber: the credit card number.
///   - amount: the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
///   - callback: the *AkuratecoCaptureCallback*.
/// - Returns: the *URLSessionDataTask*
@discardableResult
public func execute(transactionId: String,
                    payerEmail: String,
                    cardNumber: String,
                    amount: Double?,
                    callback: @escaping AkuratecoCaptureCallback) -> URLSessionDataTas
```

2. The CAPTURE Adapter operation method based on the hash data:
```swift
/// Executes the *AkuratecoCaptureService.capture* request.
/// - Parameters:
///   - transactionId: transaction ID in the Payment Platform. UUID format value.
///   - hash: special signature to validate your request to payment platform.
///   - amount: the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
///   - callback: the *AkuratecoCaptureCallback*.
/// - Returns: the *URLSessionDataTask*
@discardableResult
public func execute(transactionId: String,
                    hash: String,
                    amount: Double?,
                    callback: @escaping AkuratecoCaptureCallback) -> URLSessionDataTask
```
 
3. The `AkuratecoCaptureCallback` results:

| Result | Description |
|-|-|
| `AkuratecoCaptureResult.success` | success result. |
| `AkuratecoCaptureResult.decline` | result with the decline reason. |

#### [Go to CREDITVOID](https://github.com/akurateco/akurateco-ios-sdk/wiki/CREDITVOID)