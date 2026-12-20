> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagement/address

# CustomerEngagement.Address

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

A customer’s address collected during a customer engagement session.

## Declaration

```swift
struct Address
```

## Topics

### Getting customer details

- [emailAddress](address/emailaddress.md): The customer’s email address.
- [name](address/name.md): The customer’s full name.
- [phoneNumber](address/phonenumber.md): The customer’s phone number.
- [postalAddress](address/postaladdress.md): The customer’s postal address.

## Relationships

### Conforms To

- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Shared customer information structures

- [CustomerEngagement.CustomerInfo](customerinfo.md): A response structure that describes customer information.
- [CustomerEngagement.SignUp](signup.md): Contact information and marketing consent selections a customer provides during a sign-up request.
