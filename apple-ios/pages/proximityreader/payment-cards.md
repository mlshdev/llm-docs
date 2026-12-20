> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/payment-cards

# Payment cards (Swift)

**Framework:** Proximity Reader  
**Kind:** API Collection

Accept contactless payments and read loyalty passes with Tap to Pay on iPhone.

<a id="Overview"></a>

## Overview

To accept a payment, create a [PaymentCardReader](paymentcardreader.md) and call [prepare(using:)](paymentcardreader/prepare%28using_%29.md) to get a [PaymentCardReaderSession](paymentcardreadersession.md). Pass a [PaymentCardTransactionRequest](paymentcardtransactionrequest.md) to the session to start a read, then handle the [PaymentCardReadResult](paymentcardreadresult.md). To read loyalty passes, pass a [VASRequest](vasrequest.md) instead. When the device can’t reach the network, use Store and Forward mode to collect payments and forward them later.

Tap to Pay on iPhone requires the Tap to Pay on iPhone entitlement and a participating payment service provider that’s Level 3 certified.

## Topics

### Essentials

- [Setting up Tap to Pay on iPhone](setting-up-the-entitlement-for-tap-to-pay-on-iphone.md): Request and configure the required entitlement to support Tap to Pay on iPhone.
- [Adding support for Tap to Pay on iPhone to your app](adding-support-for-tap-to-pay-on-iphone-to-your-app.md): Configure your app to use Tap to Pay on iPhone to read contactless payment cards.

### Configuring the reader

- [PaymentCardReader](paymentcardreader.md): An object you use to configure Tap to Pay on iPhone on the current device.
- [PaymentCardReaderSession](paymentcardreadersession.md): The object you use to start reading a contactless payment or loyalty card.

### Requesting payments

- [PaymentCardTransactionRequest](paymentcardtransactionrequest.md): A request for a contactless purchase or refund that includes the purchase amount and currency information.
- [PaymentCardVerificationRequest](paymentcardverificationrequest.md): A request to verify details for a contactless payment card.
- [PaymentCardReadResult](paymentcardreadresult.md): The result of a payment card read operation.

### Reading loyalty passes

- [Accepting loyalty passes from Wallet](accepting-loyalty-passes-from-wallet.md): Set up the necessary components so your app can begin using Tap to Pay on iPhone to read and issue loyalty passes.
- [VASRequest](vasrequest.md): A request to read a contactless loyalty card and retrieve loyalty program identifiers for the person.
- [VASReadResult](vasreadresult.md): The result of a request to read loyalty card information.

### Accepting payments offline

- [prepareStoreAndForward()](paymentcardreader/preparestoreandforward%28%29.md): Configures the pipeline for reading payment or loyalty cards in Store and Forward mode.
- [StoreAndForwardPaymentCardReaderSession](storeandforwardpaymentcardreadersession.md): The object you use to start reading a contactless payment or loyalty card in Store and Forward mode.
- [PaymentCardReaderStore](paymentcardreaderstore.md): A structure that manages the store that contains all the Store and Forward reads.
- [StoreAndForwardBatch](storeandforwardbatch.md): A structure that stores the data to send to the payment service provider to process.
- [StoreAndForwardBatch.StoredPaymentCardReadResult](storeandforwardbatch/storedpaymentcardreadresult.md): A result structure that represents each payment the framework read using a Store and Forward session.
- [StoreAndForwardBatchDeletionToken](storeandforwardbatchdeletiontoken.md): A secure token that you use to delete a Store and Forward batch.
- [StoreAndForwardStatus](storeandforwardstatus.md): A structure that describes the Store and Forward session status.

### Handling errors

- [PaymentCardReaderError](paymentcardreadererror.md): An error type that indicates problems with the configuration of the reader.

## See Also

### Payment cards

- [PaymentCardReader](paymentcardreader.md): An object you use to configure Tap to Pay on iPhone on the current device.
- [PaymentCardReaderSession](paymentcardreadersession.md): The object you use to start reading a contactless payment or loyalty card.

# Payment cards (Objective-C)

**Framework:** Proximity Reader  
**Kind:** API Collection

Accept contactless payments and read loyalty passes with Tap to Pay on iPhone.

<a id="Overview"></a>

## Overview

To accept a payment, create a [PaymentCardReader](paymentcardreader.md) and call [prepare(using:)](paymentcardreader/prepare%28using_%29.md) to get a [PaymentCardReaderSession](paymentcardreadersession.md). Pass a [PaymentCardTransactionRequest](paymentcardtransactionrequest.md) to the session to start a read, then handle the [PaymentCardReadResult](paymentcardreadresult.md). To read loyalty passes, pass a [VASRequest](vasrequest.md) instead. When the device can’t reach the network, use Store and Forward mode to collect payments and forward them later.

Tap to Pay on iPhone requires the Tap to Pay on iPhone entitlement and a participating payment service provider that’s Level 3 certified.

## Topics

### Essentials

- [Setting up Tap to Pay on iPhone](setting-up-the-entitlement-for-tap-to-pay-on-iphone.md): Request and configure the required entitlement to support Tap to Pay on iPhone.
- [Adding support for Tap to Pay on iPhone to your app](adding-support-for-tap-to-pay-on-iphone-to-your-app.md): Configure your app to use Tap to Pay on iPhone to read contactless payment cards.

### Reading loyalty passes

- [Accepting loyalty passes from Wallet](accepting-loyalty-passes-from-wallet.md): Set up the necessary components so your app can begin using Tap to Pay on iPhone to read and issue loyalty passes.
