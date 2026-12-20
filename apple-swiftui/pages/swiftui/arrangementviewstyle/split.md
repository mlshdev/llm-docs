> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/arrangementviewstyle/split

# split

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

An arrangement view style that places the primary and secondary views side by side along one or more axes.

## Declaration

```swift
@export(implementation) nonisolated static var split: SplitArrangementViewStyle { get }
```

<a id="discussion"></a>

## Discussion

The split arrangement adapts its layout axis based on the available size and size class. Use this style for experiences that display two distinct pieces of content simultaneously, such as a music player alongside its lyrics or a calculator with a conversion panel.

Constrain which axes the split supports using [axes(\_:)](../splitarrangementviewstyle/axes%28__%29.md).

## See Also

### Getting arrangement view styles

- [automatic](automatic.md): Conforms when `Self` is `AutomaticArrangementViewStyle`. The default arrangement view style.
- [AutomaticArrangementViewStyle](../automaticarrangementviewstyle.md): The default arrangement view style.
- [overlay](overlay.md): Conforms when `Self` is `OverlayArrangementViewStyle`. A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [OverlayArrangementViewStyle](../overlayarrangementviewstyle.md): A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [SplitArrangementViewStyle](../splitarrangementviewstyle.md): An arrangement view style that places the primary and secondary views side by side along one or more axes.
