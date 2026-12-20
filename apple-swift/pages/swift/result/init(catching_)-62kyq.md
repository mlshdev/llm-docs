> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/result/init(catching:)-62kyq

# init(catching:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Creates a new result by evaluating a throwing closure, capturing the returned value as a success, or any thrown error as a failure.

## Declaration

```swift
init(catching body: () throws(Failure) -> Success)
```

## Parameters

- `body`: A potentially throwing closure to evaluate.

## Mentioned In

- [Preserving the Results of a Throwing Expression](../preserving-the-results-of-a-throwing-expression.md)

## See Also

### Converting a Throwing Expression to a Result

- [Preserving the Results of a Throwing Expression](../preserving-the-results-of-a-throwing-expression.md): Call the initializer that wraps a throwing expression when you need to serialize or memoize the result.
