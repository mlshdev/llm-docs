> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/storeandforwardstatus

# StoreAndForwardStatus

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 18.4+ · iPadOS 18.4+ · Mac Catalyst 18.4+

A structure that describes the Store and Forward session status.

## Declaration

```swift
struct StoreAndForwardStatus
```

<a id="overview"></a>

## Overview

A session’s `StoreAndForwardStatus` tells you when the Store and Forward session expires and how many successful reads the framework performed using a Store and Forward session.

Call [status()](storeandforwardpaymentcardreadersession/status%28%29.md) to get the current Store and Forward status for your device.

## Topics

### Getting the status

- [expiration](storeandforwardstatus/expiration.md): The date when the Store and Forward session expires.
- [readCount](storeandforwardstatus/readcount.md): The number of successful reads the framework performed using a Store and Forward session.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Accepting payments offline

- [prepareStoreAndForward()](paymentcardreader/preparestoreandforward%28%29.md): Configures the pipeline for reading payment or loyalty cards in Store and Forward mode.
- [StoreAndForwardPaymentCardReaderSession](storeandforwardpaymentcardreadersession.md): The object you use to start reading a contactless payment or loyalty card in Store and Forward mode.
- [PaymentCardReaderStore](paymentcardreaderstore.md): A structure that manages the store that contains all the Store and Forward reads.
- [StoreAndForwardBatch](storeandforwardbatch.md): A structure that stores the data to send to the payment service provider to process.
- [StoreAndForwardBatch.StoredPaymentCardReadResult](storeandforwardbatch/storedpaymentcardreadresult.md): A result structure that represents each payment the framework read using a Store and Forward session.
- [StoreAndForwardBatchDeletionToken](storeandforwardbatchdeletiontoken.md): A secure token that you use to delete a Store and Forward batch.
