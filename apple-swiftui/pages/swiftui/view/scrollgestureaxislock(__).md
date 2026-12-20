> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/scrollgestureaxislock(_:)

# scrollGestureAxisLock(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

Sets whether scrollable views within this view lock each scroll gesture to its predominant axis.

## Declaration

```swift
@MainActor @preconcurrency func scrollGestureAxisLock(_ lock: ScrollGestureAxisLock) -> some View

```

## Parameters

- `lock`: The locking behavior to apply.

<a id="return-value"></a>

## Return Value

A view that uses the specified locking behavior.

<a id="discussion"></a>

## Discussion

Use [disabled](../scrollgestureaxislock/disabled.md) so that people can pan diagonally across content like a canvas or a map. Use [directional](../scrollgestureaxislock/directional.md) to keep scrolling aligned vertically or horizontally, as in a spreadsheet.

For example, this scroll view lets people pan a floor plan freely in any direction:

```swift
ScrollView([.horizontal, .vertical]) {
    Image("FloorPlan")
}
.scrollGestureAxisLock(.disabled)
```

The locking behavior applies to the scroll views in this view hierarchy that are configured to scroll along both axes. Scroll views configured to scroll along a single axis, such as a [List](../list.md), ignore the locking behavior and pass it to the scroll views they contain. A scroll view configured to scroll along both axes doesn’t pass the locking behavior to nested child scroll views.

Pass [automatic](../scrollgestureaxislock/automatic.md) to use the platform’s default behavior.

## See Also

### Scroll controls

- [scrollPosition(\_:anchor:)](scrollposition%28__anchor_%29.md): Associates a binding to a scroll position with a scroll view within this view.
- [scrollPosition(id:anchor:)](scrollposition%28id_anchor_%29.md): Associates a binding to be updated when a scroll view within this view scrolls.
- [defaultScrollAnchor(\_:)](defaultscrollanchor%28__%29.md): Associates an anchor to control which part of the scroll view’s content should be rendered by default.
- [defaultScrollAnchor(\_:for:)](defaultscrollanchor%28__for_%29.md): Associates an anchor to control the position of a scroll view in a particular circumstance.
- [scrollTargetBehavior(\_:)](scrolltargetbehavior%28__%29.md): Sets the scroll behavior of views scrollable in the provided axes.
- [scrollTargetLayout(isEnabled:)](scrolltargetlayout%28isenabled_%29.md): Configures the outermost layout as a scroll target layout.
- [scrollInputBehavior(\_:for:)](scrollinputbehavior%28__for_%29.md): Enables or disables scrolling in scrollable views when using particular inputs.
- [scrollTransition(\_:axis:transition:)](scrolltransition%28__axis_transition_%29.md): Applies the given transition, animating between the phases of the transition as this view appears and disappears within the visible region of the containing scroll view.
- [scrollTransition(topLeading:bottomTrailing:axis:transition:)](scrolltransition%28topleading_bottomtrailing_axis_transition_%29.md): Applies the given transition, animating between the phases of the transition as this view appears and disappears within the visible region of the containing scroll view.
- [onScrollGeometryChange(for:of:action:)](onscrollgeometrychange%28for_of_action_%29.md): Adds an action to be performed when a value, created from a scroll geometry, changes.
- [onScrollTargetVisibilityChange(idType:threshold:\_:)](onscrolltargetvisibilitychange%28idtype_threshold___%29.md): Adds an action to be called with information about what views would be considered visible.
- [onScrollVisibilityChange(threshold:\_:)](onscrollvisibilitychange%28threshold___%29.md): Adds an action to be called when the view crosses the threshold to be considered on/off screen.
- [onScrollPhaseChange(\_:)](onscrollphasechange%28__%29.md): Adds an action to perform when the scroll phase of the first scroll view in the hierarchy changes.
- [ScrollGestureAxisLock](../scrollgestureaxislock.md): Controls whether a scrollable view locks scroll gestures to one axis during scrolling.
