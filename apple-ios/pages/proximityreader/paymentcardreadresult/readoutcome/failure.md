> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/paymentcardreadresult/readoutcome/failure

# PaymentCardReadResult.ReadOutcome.failure

**Framework:** Proximity Reader  
**Kind:** Case  
**Availability:** iOS 16.4+ · iPadOS 16.4+ · Mac Catalyst 17.0+

The read failed somehow, the card data may not contain all requested tags.

## Declaration

```swift
case failure
```

## See Also

### Getting the read outcome

- [PaymentCardReadResult.ReadOutcome.success](success.md): The read was successful.
- [PaymentCardReadResult.ReadOutcome.cardDeclined](carddeclined.md): The card declined this transaction.
