> Snapshot-pinned source payload for Apple Xcode and developer tools snapshot-4800061331f8; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/appintentstesting/transientappentityexpectationcallable

# TransientAppEntityExpectationCallable

**Framework:** App Intents Testing  
**Kind:** Structure  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

A value that you call with labeled property expectations to create a transient app entity expectation.

## Declaration

```swift
@dynamicCallable struct TransientAppEntityExpectationCallable
```

<a id="overview"></a>

## Overview

Get one from [expect](transientappentitydefinition/expect.md) and call it like a method. The call returns a [ResolvableTransientAppEntityExpectation](resolvabletransientappentityexpectation.md) when every argument conforms to [ResolvableIntentValueExpectation](resolvableintentvalueexpectation.md), and a [TransientAppEntityExpectation](transientappentityexpectation.md) otherwise.

## Topics

### Instance Methods

- [dynamicallyCall(withKeywordArguments:)](transientappentityexpectationcallable/dynamicallycall%28withkeywordarguments_%29-76dd7.md): Creates an expectation from property expectations that you label with property names.
- [dynamicallyCall(withKeywordArguments:)](transientappentityexpectationcallable/dynamicallycall%28withkeywordarguments_%29-78p7c.md): Creates an expectation when at least one argument isn’t a [ResolvableIntentValueExpectation](resolvableintentvalueexpectation.md).

## Relationships

### Conforms To

- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)
