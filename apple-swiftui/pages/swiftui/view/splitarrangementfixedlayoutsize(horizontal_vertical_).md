> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/splitarrangementfixedlayoutsize(horizontal:vertical:)

# splitArrangementFixedLayoutSize(horizontal:vertical:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

Sets the preferred size constraint for a view in a split arrangement style to the ideal size of the view within its container.

## Declaration

```swift
nonisolated func splitArrangementFixedLayoutSize(horizontal: Bool = true, vertical: Bool = true) -> some View

```

## Parameters

- `horizontal`: A Boolean value that indicates whether to prefer a fixed width for the view in a horizontal split.
- `vertical`: A Boolean value that indicates whether to prefer a fixed height for the view in a vertical split.

<a id="discussion"></a>

## Discussion

Add this modifier to a view in a split style [ArrangementView](../arrangementview.md), and specify `true` when you want the system to limit the view’s size to the ideal size for that axis, as the following example shows:

```swift
ArrangementView {
    ChartView()
        .splitArrangementFixedLayoutSize(horizontal: true, vertical: false)
} secondary: {
    NewsView()
}
.arrangementViewStyle(.split)
```

Note that the arrangement view may resize the view to a smaller size depending on the view’s priority.

## See Also

### Dynamically arranging a primary and secondary view

- [ArrangementView](../arrangementview.md): A view that dynamically lays out a primary and secondary view based on size class, orientation, and reserved regions.
- [arrangementViewStyle(\_:)](arrangementviewstyle%28__%29.md): Sets the style for arrangement views within this view.
- [ArrangementViewStyle](../arrangementviewstyle.md): A style that indicates how an arrangement view lays out a primary and secondary view.
- [overlayArrangementEdge(\_:)](overlayarrangementedge%28__%29.md): The horizontal edge a view in an overlay arrangement aligns to when the arrangement transitions to a landscape orientation.
- [splitArrangementLayoutRatio(\_:)](splitarrangementlayoutratio%28__%29.md): Sets the preferred size ratio for a view in a split style arrangement view.
- [splitArrangementLayoutRatio(minHorizontal:idealHorizontal:maxHorizontal:minVertical:idealVertical:maxVertical:)](splitarrangementlayoutratio%28minhorizontal_idealhorizontal_maxhorizontal_minvertical_idealvertical_maxvertical_%29.md): Sets the size ratio for a view in a split style arrangement view.
- [splitArrangementLayoutSize(minWidth:idealWidth:maxWidth:minHeight:idealHeight:maxHeight:)](splitarrangementlayoutsize%28minwidth_idealwidth_maxwidth_minheight_idealheight_maxheight_%29.md): Sets the size constraints for a view in a split style arrangement view.
