> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagement/status

# CustomerEngagement.Status

**Framework:** Proximity Reader  
**Kind:** Enumeration  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

A predefined set of customer engagement screen states.

## Declaration

```swift
enum Status
```

## Topics

### Getting the status

- [CustomerEngagement.Status.paymentCompleted](status/paymentcompleted.md): A screen indicating a payment is complete.
- [CustomerEngagement.Status.paymentFailed](status/paymentfailed.md): A screen indicating a payment failure.
- [CustomerEngagement.Status.ready](status/ready.md): A screen indicating the session is ready for customer interaction.

### Enumeration Cases

- [CustomerEngagement.Status.checkoutCompleted](status/checkoutcompleted.md): A screen indicating the checkout is complete.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Customer screen states, cart data, and cart token

- [CustomerEngagement.ShoppingCart](shoppingcart.md): A structure that describes the shopping cart content.
- [CustomerEngagement.ShoppingCart.Item](shoppingcart/item.md): An item in a shopping cart, including details like price and quantity.
- [CustomerEngagement.ShoppingCart.Summary](shoppingcart/summary-swift.struct.md): A breakdown of totals, line items, and optional footer text for a shopping cart.
- [CustomerEngagement.ShoppingCartToken](shoppingcarttoken.md): A token referencing the shopping cart.
