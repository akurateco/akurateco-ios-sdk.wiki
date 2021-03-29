This page describes the Akurateco iOS SDK Testing guide.

> Please note, that all transactions will be processed using Test engine. 

## `AkuratecoTestCard`

### 1. `AkuratecoTestCard.saleSuccess`

This card number and card expiration date must be used for testing successful sale:

- Response on successful SALE request: "action": "SALE", "result": "SUCCESS", "status": "SETTLED".
- Response on successful AUTH request: "action": "SALE", "result": "SUCCESS", "status": "PENDING".

### 2. `AkuratecoTestCard.saleFailure`

This card number and card expiration date must be used for testing unsuccessful sale:
    
- Response on unsuccessful SALE request: "action": "SALE", "result": "DECLINED", "status": "DECLINED".
- Response on unsuccessful AUTH request: "action": "SALE", "result": "DECLINED", "status": "DECLINED".

### 3. `AkuratecoTestCard.captureFailure`

This card number and card expiration date must be used for testing unsuccessful CAPTURE after successful AUTH:

- Response on successful AUTH request: "action": "SALE", "result": "SUCCESS", "status": "PENDING".
- Response on unsuccessful CAPTURE request: "action": "CAPTURE", "result": "DECLINED", "status": "PENDING".

### 4. `AkuratecoTestCard.secure3dSuccess`

This card number and card expiration date must be used for testing  successful sale after 3DS verification:

- Response on VERIFY request: "action": "SALE", "result": "REDIRECT", "status": "3DS".
- After return from ACS: "action": "SALE", "result": "SUCCESS", "status": "SETTLED".

### 5. `AkuratecoTestCard.secure3dFailure`

This card number and card expiration date must be used for testing unsuccessful sale after 3DS verification:

- Response on VERIFY request: "action": "SALE", "result": "REDIRECT", "status": "3DS".
- After return from ACS: "action": "SALE", "result": "DECLINED", "status": "DECLINED".

#### [Go to Home](https://github.com/akurateco/akurateco-ios-sdk/wiki)