> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/automaticarrangementviewstyle

# AutomaticArrangementViewStyle

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The default arrangement view style.

## Declaration

```swift
nonisolated struct AutomaticArrangementViewStyle
```

<a id="overview"></a>

## Overview

Using this style, the arrangement view resolves to a [SplitArrangementViewStyle](splitarrangementviewstyle.md). You can also use [automatic](arrangementviewstyle/automatic.md) to apply this style.

## Topics

### Initializers

- [init()](automaticarrangementviewstyle/init%28%29.md)

## Relationships

### Conforms To

- [ArrangementViewStyle](arrangementviewstyle.md)

## See Also

### Getting arrangement view styles

- [automatic](arrangementviewstyle/automatic.md): Conforms when `Self` is `AutomaticArrangementViewStyle`. The default arrangement view style.
- [overlay](arrangementviewstyle/overlay.md): Conforms when `Self` is `OverlayArrangementViewStyle`. A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [OverlayArrangementViewStyle](overlayarrangementviewstyle.md): A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [split](arrangementviewstyle/split.md): Conforms when `Self` is `SplitArrangementViewStyle`. An arrangement view style that places the primary and secondary views side by side along one or more axes.
- [SplitArrangementViewStyle](splitarrangementviewstyle.md): An arrangement view style that places the primary and secondary views side by side along one or more axes.
