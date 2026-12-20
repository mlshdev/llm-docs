> Snapshot-pinned source payload for Apple Xcode and developer tools snapshot-18151e573321; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/appintentstesting/resolvableintentvalueexpectation

# ResolvableIntentValueExpectation

**Framework:** App Intents Testing  
**Kind:** Protocol  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

A value expectation that checks a value as the caller passed it, before any query runs.

## Declaration

```swift
protocol ResolvableIntentValueExpectation : IntentValueExpectation
```

<a id="overview"></a>

## Overview

Intent parameters hold values as the caller passed them, so [expect](appintentdefinition/expect.md) accepts only expectations that conform to this protocol.

You get resolvable expectations from the framework, such as [contains(\_:)](intentvalueexpectation/contains%28__%29.md) and [isNil](intentvalueexpectation/isnil.md). Don’t declare new conformances to this protocol.

## Relationships

### Inherits From

- [IntentValueExpectation](intentvalueexpectation.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

### Inherited By

- [ResolvableAppEntityExpectation](resolvableappentityexpectation.md)

### Conforming Types

- [AnyAppEnum](anyappenum.md)
- [AppEntityDefinition](appentitydefinition.md)
- [AppEntityIdentifierExpectation](appentityidentifierexpectation.md)
- [AppEnumDefinition](appenumdefinition.md)
- [PredicateExpectation](predicateexpectation.md)
- [PrimitiveExpectation](primitiveexpectation.md)
- [ResolvableTransientAppEntityExpectation](resolvabletransientappentityexpectation.md)
- [TransientAppEntityDefinition](transientappentitydefinition.md)
