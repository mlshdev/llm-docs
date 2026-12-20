> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/scrolltargetbehavior/viewaligned(limitbehavior:)

# viewAligned(limitBehavior:)

**Framework:** SwiftUI  
**Kind:** Type Method  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+ · macOS 14.0+ · tvOS 17.0+ · visionOS 1.0+ · watchOS 10.0+

The scroll behavior that aligns scroll targets to view-based geometry.

## Declaration

```swift
@export(implementation) static func viewAligned(limitBehavior: ViewAlignedScrollTargetBehavior.LimitBehavior) -> Self
```

<a id="discussion"></a>

## Discussion

You use this behavior when a scroll view should always align its scroll targets to a rectangle that’s aligned to the geometry of a view. In the following example, the scroll view always picks an item view to settle on.

```swift
ScrollView(.horizontal) {
    LazyHStack(spacing: 10.0) {
        ForEach(items) { item in
            ItemView(item)
        }
    }
    .scrollTargetLayout()
}
.scrollTargetBehavior(.viewAligned)
.padding(.horizontal, 20.0)
```

You configure which views should be used for settling using the [scrollTargetLayout(isEnabled:)](../view/scrolltargetlayout%28isenabled_%29.md) modifier. Apply this modifier to a layout container like [LazyVStack](../lazyvstack.md) or [HStack](../hstack.md) and each individual view in that layout will be considered for alignment.

You can customize whether the view aligned behavior limits the number of views that can be scrolled at a time by using the [ViewAlignedScrollTargetBehavior.LimitBehavior](../viewalignedscrolltargetbehavior/limitbehavior.md) type. Provide a value of [always](../viewalignedscrolltargetbehavior/limitbehavior/always.md) to always have the behavior only allow a few views to be scrolled at a time.

By default, the view aligned behavior limits the number of views it scrolls when in a compact horizontal size class when scrollable in the horizontal axis, when in a compact vertical size class when scrollable in the vertical axis, and otherwise doesn’t impose any limit on the number of views that can be scrolled.

## See Also

### Getting the scroll target behavior

- [paging](paging.md): Conforms when `Self` is `PagingScrollTargetBehavior`. The scroll behavior that aligns scroll targets to container-based geometry.
- [viewAligned](viewaligned.md): Conforms when `Self` is `ViewAlignedScrollTargetBehavior`. The scroll behavior that aligns scroll targets to view-based geometry.
