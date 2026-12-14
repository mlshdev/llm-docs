> Snapshot-pinned source payload for Apple Xcode and developer tools snapshot-4800061331f8; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/appintentstesting/intentvalueexpectation/notnil

# notNil

**Framework:** App Intents Testing  
**Kind:** Type Property  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

An expectation that requires a parameter, property, or result to have a value.

## Declaration

```swift
static var notNil: PrimitiveExpectation { get }
```

<a id="discussion"></a>

## Discussion

Use this expectation to check that a value is present without checking its content.
