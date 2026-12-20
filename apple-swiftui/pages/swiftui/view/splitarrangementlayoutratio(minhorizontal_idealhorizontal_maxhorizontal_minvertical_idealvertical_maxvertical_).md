> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/splitarrangementlayoutratio(minhorizontal:idealhorizontal:maxhorizontal:minvertical:idealvertical:maxvertical:)

# splitArrangementLayoutRatio(minHorizontal:idealHorizontal:maxHorizontal:minVertical:idealVertical:maxVertical:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

Sets the size ratio for a view in a split style arrangement view.

## Declaration

```swift
nonisolated func splitArrangementLayoutRatio(minHorizontal: CGFloat? = nil, idealHorizontal: CGFloat? = nil, maxHorizontal: CGFloat? = nil, minVertical: CGFloat? = nil, idealVertical: CGFloat? = nil, maxVertical: CGFloat? = nil) -> some View

```

## Parameters

- `minHorizontal`: A float value between zero and one that indicates the minimum ratio for a horizontal split arrangement.
- `idealHorizontal`: A float value between zero and one that indicates the ideal ratio for a horizontal split arrangement.
- `maxHorizontal`: A float value between zero and one that indicates the maximum ratio for a horizontal split arrangement.
- `minVertical`: A float value between zero and one that indicates the minimum ratio for a vertical split arrangement.
- `idealVertical`: A float value between zero and one that indicates the ideal ratio for a vertical split arrangement.
- `maxVertical`: A float value between zero and one that indicates the maximum ratio for a vertical split arrangement.

<a id="discussion"></a>

## Discussion

Use this modifier when you want to customize the size of a view compared to the other view in the split arrangement, as the following example shows:

```swift
ArrangementView {
    NumpadView()
        .splitArrangementLayoutRatio(
            minHorizontal: 0.2,
            idealHorizontal: 0.3,
            maxHorizontal: 0.5,
            idealVertical: 0.4)
} secondary: {
    HistoryView()
}
.arrangementViewStyle(.split)
```

## See Also

### Dynamically arranging a primary and secondary view

- [ArrangementView](../arrangementview.md): A view that dynamically lays out a primary and secondary view based on size class, orientation, and reserved regions.
- [arrangementViewStyle(\_:)](arrangementviewstyle%28__%29.md): Sets the style for arrangement views within this view.
- [ArrangementViewStyle](../arrangementviewstyle.md): A style that indicates how an arrangement view lays out a primary and secondary view.
- [overlayArrangementEdge(\_:)](overlayarrangementedge%28__%29.md): The horizontal edge a view in an overlay arrangement aligns to when the arrangement transitions to a landscape orientation.
- [splitArrangementFixedLayoutSize(horizontal:vertical:)](splitarrangementfixedlayoutsize%28horizontal_vertical_%29.md): Sets the preferred size constraint for a view in a split arrangement style to the ideal size of the view within its container.
- [splitArrangementLayoutRatio(\_:)](splitarrangementlayoutratio%28__%29.md): Sets the preferred size ratio for a view in a split style arrangement view.
- [splitArrangementLayoutSize(minWidth:idealWidth:maxWidth:minHeight:idealHeight:maxHeight:)](splitarrangementlayoutsize%28minwidth_idealwidth_maxwidth_minheight_idealheight_maxheight_%29.md): Sets the size constraints for a view in a split style arrangement view.
