> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/arrangementviewstyle/automatic

# automatic

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The default arrangement view style.

## Declaration

```swift
@export(implementation) nonisolated static var automatic: AutomaticArrangementViewStyle { get }
```

<a id="Overview"></a>

## Overview

When you specify this style, the arrangement view uses [SplitArrangementViewStyle](../splitarrangementviewstyle.md).

## See Also

### Getting arrangement view styles

- [AutomaticArrangementViewStyle](../automaticarrangementviewstyle.md): The default arrangement view style.
- [overlay](overlay.md): Conforms when `Self` is `OverlayArrangementViewStyle`. A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [OverlayArrangementViewStyle](../overlayarrangementviewstyle.md): A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [split](split.md): Conforms when `Self` is `SplitArrangementViewStyle`. An arrangement view style that places the primary and secondary views side by side along one or more axes.
- [SplitArrangementViewStyle](../splitarrangementviewstyle.md): An arrangement view style that places the primary and secondary views side by side along one or more axes.
