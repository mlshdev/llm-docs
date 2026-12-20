> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/scrollgestureaxislock/directional

# directional

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

Scroll gestures are locked to their predominant axis.

## Declaration

```swift
static var directional: ScrollGestureAxisLock { get }
```

<a id="discussion"></a>

## Discussion

On watchOS, this affects only touch panning, as Digital Crown scrolling already moves along only one axis.
