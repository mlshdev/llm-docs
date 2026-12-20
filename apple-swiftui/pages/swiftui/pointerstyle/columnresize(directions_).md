> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/pointerstyle/columnresize(directions:)

# columnResize(directions:)

**Framework:** SwiftUI  
**Kind:** Type Method  
**Availability:** macOS 15.0+

The pointer style for resizing a column, or vertical division.

## Declaration

```swift
static func columnResize(directions: HorizontalDirection.Set) -> PointerStyle
```

## Parameters

- `directions`: The horizontal directions in which a column can be resized. This must not be empty.

<a id="return-value"></a>

## Return Value

A pointer style for resizing a column.

<a id="discussion"></a>

## Discussion

The following table shows the pointer style for each set of directions in a left-to-right layout:

| Directions | Pointer |
| --- | --- |
| `.leading` | ![A vertical bar with an arrow pointing left.](https://developer.apple.com/images/com.apple.SwiftUI/PointerStyle-columnResize-leading@2x.png) |
| `.trailing` | ![A vertical bar with an arrow pointing right.](https://developer.apple.com/images/com.apple.SwiftUI/PointerStyle-columnResize-trailing@2x.png) |
| `.all` | ![A vertical bar with arrows pointing left and right.](https://developer.apple.com/images/com.apple.SwiftUI/PointerStyle-columnResize@2x.png) |

You may apply this pointer style to a single view or a view hierarchy using the [pointerStyle(\_:)](../view/pointerstyle%28__%29.md) modifier.

## See Also

### Getting built-in pointer styles

- [default](default.md): The pointer style that uses the default platform appearance.
- [horizontalText](horizontaltext.md): The pointer style appropriate for selecting or inserting text in a horizontal layout.
- [verticalText](verticaltext.md): The pointer style appropriate for selecting or inserting text in a vertical layout.
- [rectSelection](rectselection.md): The pointer style appropriate for precise rectangular selection, such as selecting a portion of an image or multiple lines of text.
- [grabIdle](grabidle.md): The pointer style appropriate to indicate that dragging to reposition content within specific bounds, such as panning a large image, is possible.
- [grabActive](grabactive.md): The pointer style appropriate for actively dragging to reposition content within specific bounds, such as panning a large image.
- [link](link.md): The pointer style appropriate for content opens a URL link to a webpage, document, or other item when clicked.
- [zoomIn](zoomin.md): The pointer style appropriate to indicate that the content can be zoomed in.
- [zoomOut](zoomout.md): The pointer style appropriate to indicate that the content can be zoomed out.
- [frameResize(position:directions:)](frameresize%28position_directions_%29.md): The pointer style for resizing a rectangular frame from a specific edge or corner.
- [rowResize(directions:)](rowresize%28directions_%29.md): The pointer style for resizing a row, or horizontal division.
