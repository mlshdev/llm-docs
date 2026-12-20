> Snapshot-pinned source payload for Apple Xcode and developer tools snapshot-18151e573321; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/appintentstesting/transientappentitydefinition/expect

# expect

**Framework:** App Intents Testing  
**Kind:** Instance Property  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

A callable that creates a transient app entity expectation from labeled property expectations.

## Declaration

```swift
var expect: TransientAppEntityExpectationCallable { get }
```

<a id="discussion"></a>

## Discussion

Call `expect` with a labeled argument for each property you want to check. Omit a property or pass `nil` to leave it unchecked, and pass [isNil](../intentvalueexpectation/isnil.md) to expect it to be absent.
