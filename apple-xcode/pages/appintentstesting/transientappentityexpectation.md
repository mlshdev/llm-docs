> Snapshot-pinned source payload for Apple Xcode and developer tools snapshot-18151e573321; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/appintentstesting/transientappentityexpectation

# TransientAppEntityExpectation

**Framework:** App Intents Testing  
**Kind:** Structure  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

An expectation that checks a transient app entity’s type and property values, including properties that hold an entity checked by an [AppEntityExpectation](appentityexpectation.md).

## Declaration

```swift
struct TransientAppEntityExpectation
```

<a id="overview"></a>

## Overview

You don’t create one directly. [expect](transientappentitydefinition/expect.md) returns this type when any property expectation isn’t a [ResolvableIntentValueExpectation](resolvableintentvalueexpectation.md). Pass it to an intent’s result expectation or wherever a property holds a transient entity. An intent parameter doesn’t accept it.

## Relationships

### Conforms To

- [IntentValueExpectation](intentvalueexpectation.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)
- [TransientAppEntityExpectationProviding](transientappentityexpectationproviding.md)
