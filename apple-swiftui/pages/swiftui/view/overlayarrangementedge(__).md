> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/overlayarrangementedge(_:)

# overlayArrangementEdge(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The horizontal edge a view in an overlay arrangement aligns to when the arrangement transitions to a landscape orientation.

## Declaration

```swift
nonisolated func overlayArrangementEdge(_ edge: HorizontalEdge?) -> some View

```

## Parameters

- `edge`: The horizontal edge against which the arrangement aligns the view.

<a id="discussion"></a>

## Discussion

Use this modifier to anchor the given view when its overlay layout transitions into a landscape orientation. For example, to move the view to the trailing side of the arrangement view, use the [HorizontalEdge.trailing](../horizontaledge/trailing.md) edge.

```swift
var body: some View {
    ArrangementView {
        ControlsView()
            .overlayArrangementEdge(.trailing)
    } secondary: {
        ContentView()
    }
}
```

## See Also

### Dynamically arranging a primary and secondary view

- [ArrangementView](../arrangementview.md): A view that dynamically lays out a primary and secondary view based on size class, orientation, and reserved regions.
- [arrangementViewStyle(\_:)](arrangementviewstyle%28__%29.md): Sets the style for arrangement views within this view.
- [ArrangementViewStyle](../arrangementviewstyle.md): A style that indicates how an arrangement view lays out a primary and secondary view.
- [splitArrangementFixedLayoutSize(horizontal:vertical:)](splitarrangementfixedlayoutsize%28horizontal_vertical_%29.md): Sets the preferred size constraint for a view in a split arrangement style to the ideal size of the view within its container.
- [splitArrangementLayoutRatio(\_:)](splitarrangementlayoutratio%28__%29.md): Sets the preferred size ratio for a view in a split style arrangement view.
- [splitArrangementLayoutRatio(minHorizontal:idealHorizontal:maxHorizontal:minVertical:idealVertical:maxVertical:)](splitarrangementlayoutratio%28minhorizontal_idealhorizontal_maxhorizontal_minvertical_idealvertical_maxvertical_%29.md): Sets the size ratio for a view in a split style arrangement view.
- [splitArrangementLayoutSize(minWidth:idealWidth:maxWidth:minHeight:idealHeight:maxHeight:)](splitarrangementlayoutsize%28minwidth_idealwidth_maxwidth_minheight_idealheight_maxheight_%29.md): Sets the size constraints for a view in a split style arrangement view.
