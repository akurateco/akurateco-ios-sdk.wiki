This page describes the Akurateco iOS SDK adapters.

## Adapters

Adapter maps the raw Payment Platform API Action to the native iOS SDK method.

All of the adapters listed in the `AkuratecoAdapterFactory` class.

For example, to acquire the SALE adapter, call the following function:

```kotlin
let factory = AkuratecoAdapterFactory()
let saleAdapter = factory.createSale()
```

The acquiring of each Adapter will check the AkuratecoSDK initialization status.

The `fatalError("Akurateko SDK is not configured")` will be thrown in case of failed initialization.

This is the list of all possible Akurateco iOS SDK Adapters:

| Adapter | Description |
|-|-|
| [`AkuratecoSaleAdapter`](https://github.com/akurateco/akurateco-ios-sdk/wiki/SALE) | Creates SALE or AUTH transaction |
| [`AkuratecoCaptureAdapter`](https://github.com/akurateco/akurateco-ios-sdk/wiki/CAPTURE) | Creates CAPTURE transaction |
| [`AkuratecoCreditvoidAdapter`](https://github.com/akurateco/akurateco-ios-sdk/wiki/CREDITVOID) | Creates REVERSAL or REFUND transaction |
| [`AkuratecoGetTransactionStatusAdapter`](https://github.com/akurateco/akurateco-ios-sdk/wiki/GET_TRANS_STATUS) | Gets status of the transaction in Payment Platform |
| [`AkuratecoGetTransactionDetailsAdapter`](https://github.com/akurateco/akurateco-ios-sdk/wiki/GET_TRANS_DETAILS) | Gets details of the order from Payment platform |
| [`AkuratecoRecurringSaleAdapter`](https://github.com/akurateco/akurateco-ios-sdk/wiki/RECURRING_SALE) | Creates SALE or AUTH transaction using previously used cardholder data |

#### [Go to Models](https://github.com/akurateco/akurateco-ios-sdk/wiki/Models)