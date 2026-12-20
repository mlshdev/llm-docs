> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/storeandforwardbatch/storedpaymentcardreadresult

# StoreAndForwardBatch.StoredPaymentCardReadResult

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 18.4+ · iPadOS 18.4+ · Mac Catalyst 18.4+

A result structure that represents each payment the framework read using a Store and Forward session.

## Declaration

```swift
struct StoredPaymentCardReadResult
```

## Topics

### Instance Properties

- [generalCardData](storedpaymentcardreadresult/generalcarddata.md): A Base64-encoded string that contains general cardholder and terminal data in tag-length-value (TLV) format.
- [id](storedpaymentcardreadresult/id.md): The unique identifier for the payment.
- [paymentCardData](storedpaymentcardreadresult/paymentcarddata.md): A Base64-encoded string that contains the encrypted payment information to send to your payment provider.
- [signature](storedpaymentcardreadresult/signature.md): The signature, as a Base64-encoded string, that guarantees the integrity of the payment

## Relationships

### Conforms To

- [Encodable](https://developer.apple.com/documentation/swift/encodable)
- [Identifiable](https://developer.apple.com/documentation/swift/identifiable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Accepting payments offline

- [prepareStoreAndForward()](../paymentcardreader/preparestoreandforward%28%29.md): Configures the pipeline for reading payment or loyalty cards in Store and Forward mode.
- [StoreAndForwardPaymentCardReaderSession](../storeandforwardpaymentcardreadersession.md): The object you use to start reading a contactless payment or loyalty card in Store and Forward mode.
- [PaymentCardReaderStore](../paymentcardreaderstore.md): A structure that manages the store that contains all the Store and Forward reads.
- [StoreAndForwardBatch](../storeandforwardbatch.md): A structure that stores the data to send to the payment service provider to process.
- [StoreAndForwardBatchDeletionToken](../storeandforwardbatchdeletiontoken.md): A secure token that you use to delete a Store and Forward batch.
- [StoreAndForwardStatus](../storeandforwardstatus.md): A structure that describes the Store and Forward session status.
