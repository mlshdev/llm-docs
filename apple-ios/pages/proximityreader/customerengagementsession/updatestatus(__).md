> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagementsession/updatestatus(_:)

# updateStatus(\_:)

**Framework:** Proximity Reader  
**Kind:** Instance Method  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

Updates the status on the customer’s screen.

## Declaration

```swift
final func updateStatus(_ status: CustomerEngagement.Status) async throws
```

## Parameters

- `status`: An enum that defines a fixed status text which includes a title and a subtitle.

## Mentioned In

- [Adding support for Tap to Share to your app](../adding-support-for-tap-to-share-to-your-app.md)

<a id="discussion"></a>

## Discussion

When there isn’t any form, like a sign-up form being displayed, the screen defaults to [CustomerEngagement.Status.ready](../customerengagement/status/ready.md) unless there is a [CustomerEngagement.ShoppingCart](../customerengagement/shoppingcart.md). [CustomerEngagement.Status.ready](../customerengagement/status/ready.md) resets the default screen from [CustomerEngagement.ShoppingCart](../customerengagement/shoppingcart.md).

> **Throws**

> [CustomerEngagementSession.Error](error.md) if the request fails.

## See Also

### Updating the customer status and cart

- [updateShoppingCart(\_:)](updateshoppingcart%28__%29.md): Updates the shopping cart on the customer’s device.
- [CustomerEngagement.Status](../customerengagement/status.md): A predefined set of customer engagement screen states.
- [CustomerEngagement.ShoppingCart](../customerengagement/shoppingcart.md): A structure that describes the shopping cart content.
- [CustomerEngagement.ShoppingCartToken](../customerengagement/shoppingcarttoken.md): A token referencing the shopping cart.
