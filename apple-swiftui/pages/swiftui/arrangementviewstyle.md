> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/arrangementviewstyle

# ArrangementViewStyle

**Framework:** SwiftUI  
**Kind:** Protocol  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

A style that indicates how an arrangement view lays out a primary and secondary view.

## Declaration

```swift
@MainActor @preconcurrency protocol ArrangementViewStyle
```

<a id="overview"></a>

## Overview

Set an arrangement view style with the [arrangementViewStyle(\_:)](view/arrangementviewstyle%28__%29.md) view modifier on an [ArrangementView](arrangementview.md), as the following example shows:

```swift
ArrangementView {
    PlayerControls()
} secondary: {
    VideoPlayer()
}
.arrangementViewStyle(.overlay) 
```

## Topics

### Getting arrangement view styles

- [automatic](arrangementviewstyle/automatic.md): Conforms when `Self` is `AutomaticArrangementViewStyle`. The default arrangement view style.
- [AutomaticArrangementViewStyle](automaticarrangementviewstyle.md): The default arrangement view style.
- [overlay](arrangementviewstyle/overlay.md): Conforms when `Self` is `OverlayArrangementViewStyle`. A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [OverlayArrangementViewStyle](overlayarrangementviewstyle.md): A style that layers the primary view over the secondary view, or places the views side by side on a folded display.
- [split](arrangementviewstyle/split.md): Conforms when `Self` is `SplitArrangementViewStyle`. An arrangement view style that places the primary and secondary views side by side along one or more axes.
- [SplitArrangementViewStyle](splitarrangementviewstyle.md): An arrangement view style that places the primary and secondary views side by side along one or more axes.

### Creating a view using an arrangement view style

- [makeBody(configuration:)](arrangementviewstyle/makebody%28configuration_%29.md): Creates a view for the arrangement view style from the configuration.
- [Body](arrangementviewstyle/body.md)
- [ArrangementViewStyle.Configuration](arrangementviewstyle/configuration.md): The configuration the style uses to create the arrangement view.

## Relationships

### Conforming Types

- [AutomaticArrangementViewStyle](automaticarrangementviewstyle.md)
- [OverlayArrangementViewStyle](overlayarrangementviewstyle.md)
- [SplitArrangementViewStyle](splitarrangementviewstyle.md)

## See Also

### Dynamically arranging a primary and secondary view

- [ArrangementView](arrangementview.md): A view that dynamically lays out a primary and secondary view based on size class, orientation, and reserved regions.
- [arrangementViewStyle(\_:)](view/arrangementviewstyle%28__%29.md): Sets the style for arrangement views within this view.
- [overlayArrangementEdge(\_:)](view/overlayarrangementedge%28__%29.md): The horizontal edge a view in an overlay arrangement aligns to when the arrangement transitions to a landscape orientation.
- [splitArrangementFixedLayoutSize(horizontal:vertical:)](view/splitarrangementfixedlayoutsize%28horizontal_vertical_%29.md): Sets the preferred size constraint for a view in a split arrangement style to the ideal size of the view within its container.
- [splitArrangementLayoutRatio(\_:)](view/splitarrangementlayoutratio%28__%29.md): Sets the preferred size ratio for a view in a split style arrangement view.
- [splitArrangementLayoutRatio(minHorizontal:idealHorizontal:maxHorizontal:minVertical:idealVertical:maxVertical:)](view/splitarrangementlayoutratio%28minhorizontal_idealhorizontal_maxhorizontal_minvertical_idealvertical_maxvertical_%29.md): Sets the size ratio for a view in a split style arrangement view.
- [splitArrangementLayoutSize(minWidth:idealWidth:maxWidth:minHeight:idealHeight:maxHeight:)](view/splitarrangementlayoutsize%28minwidth_idealwidth_maxwidth_minheight_idealheight_maxheight_%29.md): Sets the size constraints for a view in a split style arrangement view.
