> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/paymentcardreader/fetchpaymentcardreaderstore()

# fetchPaymentCardReaderStore()

**Framework:** Proximity Reader  
**Kind:** Instance Method  
**Availability:** iOS 18.4+ · iPadOS 18.4+ · Mac Catalyst 18.4+

Returns a store containing the read results the framework obtained using a Store and Forward session.

## Declaration

```swift
func fetchPaymentCardReaderStore() throws -> PaymentCardReaderStore
```

<a id="return-value"></a>

## Return Value

[PaymentCardReaderStore](../paymentcardreaderstore.md) when successful.

<a id="discussion"></a>

## Discussion

> **Throws**

> [PaymentCardReaderError](../paymentcardreadererror.md) if the method fails to retrieve the store.

## See Also

### Using Store and Forward mode

- [prepareStoreAndForward()](preparestoreandforward%28%29.md): Configures the pipeline for reading payment or loyalty cards in Store and Forward mode.
