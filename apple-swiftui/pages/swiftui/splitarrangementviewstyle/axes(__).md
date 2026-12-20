> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/splitarrangementviewstyle/axes(_:)

# axes(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

Creates a split arrangement that lays out its views along the axes you provide.

## Declaration

```swift
nonisolated func axes(_ axes: Axis.Set) -> SplitArrangementViewStyle
```

<a id="discussion"></a>

## Discussion

For axes that you don’t include, the arrangement only displays the primary view.
