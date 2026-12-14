> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/init(_:)

# init(\_:)

**Framework:** AudioAccessoryKit  
**Kind:** Initializer  
**Availability:** iOS 27.0+

Initializes a head-tracking feature with a handler factory that you provide.

## Declaration

```swift
init(_ handlerFactory: @escaping @Sendable () -> any AudioAccessoryHeadTracking.Handler)
```

## Parameters

- `handlerFactory`: A closure that returns a new [AudioAccessoryHeadTracking.Handler](handler.md) instance for each session that starts.

<a id="discussion"></a>

## Discussion

The framework calls this closure once for every new head-tracking session to provide each session its own handler.
