> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagement/shoppingcart/summary-swift.struct

# CustomerEngagement.ShoppingCart.Summary

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

A breakdown of totals, line items, and optional footer text for a shopping cart.

## Declaration

```swift
struct Summary
```

## Topics

### Structures

- [CustomerEngagement.ShoppingCart.Summary.LineItem](summary-swift.struct/lineitem.md): A label and value pair of text in the summary section.

### Initializers

- [init(summaryLines:footer:total:)](summary-swift.struct/init%28summarylines_footer_total_%29.md)

### Instance Properties

- [footer](summary-swift.struct/footer.md): A multiline text at the bottom of the summary section.
- [summaryLines](summary-swift.struct/summarylines.md): An array of label-value pairs listing taxes, discounts, or other cart-level entries in the summary. These entries apply to the entire cart rather than individual line items.
- [total](summary-swift.struct/total.md): A decimal value indicating the total amount of the shopping cart.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Customer screen states, cart data, and cart token

- [CustomerEngagement.Status](../status.md): A predefined set of customer engagement screen states.
- [CustomerEngagement.ShoppingCart](../shoppingcart.md): A structure that describes the shopping cart content.
- [CustomerEngagement.ShoppingCart.Item](item.md): An item in a shopping cart, including details like price and quantity.
- [CustomerEngagement.ShoppingCartToken](../shoppingcarttoken.md): A token referencing the shopping cart.
