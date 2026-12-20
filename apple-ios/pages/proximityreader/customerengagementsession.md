> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagementsession

# CustomerEngagementSession

**Framework:** Proximity Reader  
**Kind:** Class  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

The object you create to discover a customer’s device and send requests to the customer.

## Declaration

```swift
final class CustomerEngagementSession
```

## Mentioned In

- [Adding support for Tap to Share to your app](adding-support-for-tap-to-share-to-your-app.md)

<a id="Overview"></a>

## Overview

Use a `CustomerEngagementSession` object to manage your session with the customer’s device. Start your engagement by calling [open(using:)](customerengagementsession/open%28using_%29.md), which returns when the devices are brought together. Call [close()](customerengagementsession/close%28%29.md) to end your session with the customer.

## Topics

### Adopting Tap to Share

- [Adding support for Tap to Share to your app](adding-support-for-tap-to-share-to-your-app.md): Request and share customer information on device.

### Configuring a session

- [init(configuration:)](customerengagementsession/init%28configuration_%29.md): Creates a customer engagement session with the specified configuration.
- [CustomerEngagementSession.Configuration](customerengagementsession/configuration-swift.struct.md): A set of configuration options for a customer engagement session.
- [configuration](customerengagementsession/configuration-swift.property.md): Configuration for this session.
- [open(using:)](customerengagementsession/open%28using_%29.md): Opens the engagement session.
- [close()](customerengagementsession/close%28%29.md): Closes the engagement session.
- [CustomerEngagement.Token](customerengagement/token.md): A token that authenticates access to a customer engagement session.

### Getting customer configuration

- [CustomerEngagementSession.CustomerConfiguration](customerengagementsession/customerconfiguration-swift.struct.md): A structure that contains configuration details for the connected customer device.
- [customerConfiguration](customerengagementsession/customerconfiguration-swift.property.md): A structure containing configuration information of the customer device.
- [CustomerEngagementSession.PeerClientType](customerengagementsession/peerclienttype.md): A value that indicates the type of connected peer client.

### Associating a customer and resuming a session

- [CustomerEngagementSession.Token](customerengagementsession/token-swift.struct.md): A session token.
- [token](customerengagementsession/token-swift.property.md): The session token.

### Getting events during a session

- [CustomerEngagementSession.Event](customerengagementsession/event.md): Events that occur during a customer engagement session.
- [events](customerengagementsession/events.md): An asynchronous sequence of events that occur during the engagement session.

### Requesting and getting customer information

- [requestCustomerInfo(for:fields:message:)](customerengagementsession/requestcustomerinfo%28for_fields_message_%29.md): Opens a form so that the customer can share the contact information.
- [requestAddress(for:fields:message:)](customerengagementsession/requestaddress%28for_fields_message_%29.md): Opens a form so that the customer can share the postal address and additionally collect email address and phone number.
- [requestPayment(for:using:delegate:)](customerengagementsession/requestpayment%28for_using_delegate_%29.md): Opens a form so a customer can select a payment option.
- [CustomerEngagementSession.Purpose](customerengagementsession/purpose.md): The purpose of a customer information request.
- [CustomerEngagementSession.Field](customerengagementsession/field.md): The contact information field in a customer request form.

### Requesting a sign-up

- [requestSignup(for:fields:message:emailConsent:smsConsent:termsAndConditions:)](customerengagementsession/requestsignup%28for_fields_message_emailconsent_smsconsent_termsandconditions_%29.md): Opens a form so that the customer can share the contact information for the purpose of sign-up activity.
- [CustomerEngagementSession.ConsentOption](customerengagementsession/consentoption.md): An option on the sign-up form to receive promotional emails and text messages.

### Reading shared customer information

- [CustomerEngagement.CustomerInfo](customerengagement/customerinfo.md): A response structure that describes customer information.
- [CustomerEngagement.SignUp](customerengagement/signup.md): Contact information and marketing consent selections a customer provides during a sign-up request.
- [CustomerEngagement.Address](customerengagement/address.md): A customer’s address collected during a customer engagement session.

### Updating the customer status and cart

- [updateStatus(\_:)](customerengagementsession/updatestatus%28__%29.md): Updates the status on the customer’s screen.
- [updateShoppingCart(\_:)](customerengagementsession/updateshoppingcart%28__%29.md): Updates the shopping cart on the customer’s device.
- [CustomerEngagement.Status](customerengagement/status.md): A predefined set of customer engagement screen states.
- [CustomerEngagement.ShoppingCart](customerengagement/shoppingcart.md): A structure that describes the shopping cart content.
- [CustomerEngagement.ShoppingCartToken](customerengagement/shoppingcarttoken.md): A token referencing the shopping cart.

### Adding a pass to Wallet

- [addPass(\_:)](customerengagementsession/addpass%28__%29.md): Asks the customer to confirm adding a Pass to Wallet.

### Handling errors

- [CustomerEngagementSession.Error](customerengagementsession/error.md): Errors that can occur during the engagement session.

## Relationships

### Conforms To

- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Customer engagement

- [Customer engagement](customer-engagement.md): Exchange information with customers, such as sign-ups, shopping carts, and payments, with Tap to Share.
- [CustomerEngagement](customerengagement.md): An enumeration of the shared data between the merchant and customer.
