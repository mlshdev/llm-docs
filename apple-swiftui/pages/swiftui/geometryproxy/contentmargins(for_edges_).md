> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/geometryproxy/contentmargins(for:edges:)

# contentMargins(for:edges:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The insets of a content margin guide for the given edges.

## Declaration

```swift
func contentMargins(for guide: ContentMarginGuide, edges: Edge.Set = .all) -> EdgeInsets
```

## Parameters

- `guide`: The guide that provides the insets.
- `edges`: The edges to read insets for.

<a id="return-value"></a>

## Return Value

The insets `guide` provides for `edges`. Edges not in the set have a value of zero.

<a id="discussion"></a>

## Discussion

Read a guide when you need its value rather than the inset, like a view that draws its own content:

```swift
GeometryReader { proxy in
    Canvas { context, size in
        drawChart(
            in: context, size: size,
            insets: proxy.contentMargins(for: .container, edges: .horizontal))
    }
}
```

## See Also

### Accessing geometry characteristics

- [bounds(of:)](bounds%28of_%29.md): Returns the given coordinate space’s bounds rectangle, converted to the local coordinate space.
- [concentricCornerRadii](concentriccornerradii.md): The concentric corner radii for this view’s bounds relative to the container shape.
- [concentricCornerRadii(in:)](concentriccornerradii%28in_%29.md): Returns the concentric corner radii for the specified frame relative to the container shape.
- [containerCornerInsets](containercornerinsets.md): Returns the corner insets of the container view. Use this value to adjust the geometry of a view based on the overlapping corner insets of the container view. Corner insets may include pieces of system UI as well as the corner radii for windows and presentations.
- [size](size.md): The size of the container view.
- [safeAreaInsets](safeareainsets.md): The safe area inset of the container view.
- [subscript(\_:)](subscript%28__%29.md): Resolves the value of an anchor to the container view.
- [transform(in:)](transform%28in_%29.md): The container view’s 3D transform converted to a defined coordinate space.
- [frame(in:)](frame%28in_%29.md): Returns the container view’s bounds rectangle, converted to a defined coordinate space.
