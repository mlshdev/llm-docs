> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagement/shoppingcarttoken

# CustomerEngagement.ShoppingCartToken

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

A token referencing the shopping cart.

## Declaration

```swift
struct ShoppingCartToken
```

## Mentioned In

- [Adding support for Tap to Share to your app](../adding-support-for-tap-to-share-to-your-app.md)

<a id="overview"></a>

## Overview

Use this token to make a payment request.

## Relationships

### Conforms To

- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Customer screen states, cart data, and cart token

- [CustomerEngagement.Status](status.md): A predefined set of customer engagement screen states.
- [CustomerEngagement.ShoppingCart](shoppingcart.md): A structure that describes the shopping cart content.
- [CustomerEngagement.ShoppingCart.Item](shoppingcart/item.md): An item in a shopping cart, including details like price and quantity.
- [CustomerEngagement.ShoppingCart.Summary](shoppingcart/summary-swift.struct.md): A breakdown of totals, line items, and optional footer text for a shopping cart.
