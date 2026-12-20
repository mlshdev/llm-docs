> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/scrollgestureaxislock

# ScrollGestureAxisLock

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

Controls whether a scrollable view locks scroll gestures to one axis during scrolling.

## Declaration

```swift
struct ScrollGestureAxisLock
```

<a id="overview"></a>

## Overview

When a scrollable view scrolls along both axes, the system can lock each scroll gesture to its predominant axis, so that a mostly vertical gesture scrolls only vertically. Pass a value of this type to the [scrollGestureAxisLock(\_:)](view/scrollgestureaxislock%28__%29.md) modifier.

## Topics

### Type Properties

- [automatic](scrollgestureaxislock/automatic.md): Uses the platform’s default behavior for locking scroll gestures.
- [directional](scrollgestureaxislock/directional.md): Scroll gestures are locked to their predominant axis.
- [disabled](scrollgestureaxislock/disabled.md): Scroll gestures can move along both axes at once.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Scroll controls

- [scrollPosition(\_:anchor:)](view/scrollposition%28__anchor_%29.md): Associates a binding to a scroll position with a scroll view within this view.
- [scrollPosition(id:anchor:)](view/scrollposition%28id_anchor_%29.md): Associates a binding to be updated when a scroll view within this view scrolls.
- [defaultScrollAnchor(\_:)](view/defaultscrollanchor%28__%29.md): Associates an anchor to control which part of the scroll view’s content should be rendered by default.
- [defaultScrollAnchor(\_:for:)](view/defaultscrollanchor%28__for_%29.md): Associates an anchor to control the position of a scroll view in a particular circumstance.
- [scrollTargetBehavior(\_:)](view/scrolltargetbehavior%28__%29.md): Sets the scroll behavior of views scrollable in the provided axes.
- [scrollTargetLayout(isEnabled:)](view/scrolltargetlayout%28isenabled_%29.md): Configures the outermost layout as a scroll target layout.
- [scrollInputBehavior(\_:for:)](view/scrollinputbehavior%28__for_%29.md): Enables or disables scrolling in scrollable views when using particular inputs.
- [scrollTransition(\_:axis:transition:)](view/scrolltransition%28__axis_transition_%29.md): Applies the given transition, animating between the phases of the transition as this view appears and disappears within the visible region of the containing scroll view.
- [scrollTransition(topLeading:bottomTrailing:axis:transition:)](view/scrolltransition%28topleading_bottomtrailing_axis_transition_%29.md): Applies the given transition, animating between the phases of the transition as this view appears and disappears within the visible region of the containing scroll view.
- [onScrollGeometryChange(for:of:action:)](view/onscrollgeometrychange%28for_of_action_%29.md): Adds an action to be performed when a value, created from a scroll geometry, changes.
- [onScrollTargetVisibilityChange(idType:threshold:\_:)](view/onscrolltargetvisibilitychange%28idtype_threshold___%29.md): Adds an action to be called with information about what views would be considered visible.
- [onScrollVisibilityChange(threshold:\_:)](view/onscrollvisibilitychange%28threshold___%29.md): Adds an action to be called when the view crosses the threshold to be considered on/off screen.
- [onScrollPhaseChange(\_:)](view/onscrollphasechange%28__%29.md): Adds an action to perform when the scroll phase of the first scroll view in the hierarchy changes.
- [scrollGestureAxisLock(\_:)](view/scrollgestureaxislock%28__%29.md): Sets whether scrollable views within this view lock each scroll gesture to its predominant axis.
