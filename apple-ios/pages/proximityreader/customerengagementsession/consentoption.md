> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagementsession/consentoption

# CustomerEngagementSession.ConsentOption

**Framework:** Proximity Reader  
**Kind:** Enumeration  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

An option on the sign-up form to receive promotional emails and text messages.

## Declaration

```swift
enum ConsentOption
```

## Topics

### Enumeration Cases

- [CustomerEngagementSession.ConsentOption.hidden](consentoption/hidden.md): Hides the option.
- [CustomerEngagementSession.ConsentOption.preSelected](consentoption/preselected.md): Deprecated. Shows the customer the receive promotions option with a default preference.
- [CustomerEngagementSession.ConsentOption.visible](consentoption/visible.md): Shows the option with no default selected.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Requesting a sign-up

- [requestSignup(for:fields:message:emailConsent:smsConsent:termsAndConditions:)](requestsignup%28for_fields_message_emailconsent_smsconsent_termsandconditions_%29.md): Opens a form so that the customer can share the contact information for the purpose of sign-up activity.
