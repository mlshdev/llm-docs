> Snapshot-pinned source payload for Apple Xcode and developer tools snapshot-18151e573321; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/appintentstesting/transientappentityexpectationproviding

# TransientAppEntityExpectationProviding

**Framework:** App Intents Testing  
**Kind:** Protocol  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

A value expectation that checks a transient app entity’s type and, optionally, its property values.

## Declaration

```swift
protocol TransientAppEntityExpectationProviding : IntentValueExpectation
```

<a id="overview"></a>

## Overview

Create one by calling [expect](transientappentitydefinition/expect.md), or use a [TransientAppEntityDefinition](transientappentitydefinition.md) directly to check only the entity’s type. Don’t declare new conformances to this protocol.

## Relationships

### Inherits From

- [IntentValueExpectation](intentvalueexpectation.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

### Conforming Types

- [ResolvableTransientAppEntityExpectation](resolvabletransientappentityexpectation.md)
- [TransientAppEntityDefinition](transientappentitydefinition.md)
- [TransientAppEntityExpectation](transientappentityexpectation.md)
