> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/paymentcardreadresult/cardexpirationstate-swift.enum

# PaymentCardReadResult.CardExpirationState

**Framework:** Proximity Reader  
**Kind:** Enumeration  
**Availability:** iOS 18.4+ · iPadOS 18.4+ · Mac Catalyst 18.4+

Values that describe the expiration state of the card that the system read.

## Declaration

```swift
enum CardExpirationState
```

## Topics

### Enumeration Cases

- [PaymentCardReadResult.CardExpirationState.expired](cardexpirationstate-swift.enum/expired.md): The card is expired.
- [PaymentCardReadResult.CardExpirationState.invalid](cardexpirationstate-swift.enum/invalid.md): The card expiration date is invalid.
- [PaymentCardReadResult.CardExpirationState.notExpired](cardexpirationstate-swift.enum/notexpired.md): The card is valid.
- [PaymentCardReadResult.CardExpirationState.unknown](cardexpirationstate-swift.enum/unknown.md): The card expiration date is not available.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)
