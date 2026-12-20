> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/allowshittesting(_:)

# allowsHitTesting(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 13.0+ · iPadOS 13.0+ · Mac Catalyst 13.0+ · macOS 10.15+ · tvOS 13.0+ · visionOS 1.0+ · watchOS 6.0+

Configures whether this view participates in hit test operations.

## Declaration

```swift
nonisolated func allowsHitTesting(_ enabled: Bool) -> some View

```

<a id="discussion"></a>

## Discussion

Specify `true` to indicate this view participates in hit testing for a method such as [hitTest(\_:)](../nshostingview/hittest%28__%29.md) to determine whether a point is inside a view. Otherwise specify `false`.

For more information, see [hitTest(\_:)](https://developer.apple.com/documentation/appkit/nsview/hittest%28_:%29).
