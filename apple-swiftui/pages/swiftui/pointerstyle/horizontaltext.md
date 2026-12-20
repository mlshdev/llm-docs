> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/pointerstyle/horizontaltext

# horizontalText

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** macOS 15.0+

The pointer style appropriate for selecting or inserting text in a horizontal layout.

## Declaration

```swift
static let horizontalText: PointerStyle
```

<a id="discussion"></a>

## Discussion

This pointer style is sometimes referred to as the I-beam pointer. You may apply this pointer style to a single view or a view hierarchy using the [pointerStyle(\_:)](../view/pointerstyle%28__%29.md) modifier.

The following image shows the horizontal text pointer:

![An I-beam pointer with a vertical bar and a short crossbar at each](https://developer.apple.com/images/com.apple.SwiftUI/PointerStyle-horizontalText@2x.png)

## See Also

### Getting built-in pointer styles

- [default](default.md): The pointer style that uses the default platform appearance.
- [verticalText](verticaltext.md): The pointer style appropriate for selecting or inserting text in a vertical layout.
- [rectSelection](rectselection.md): The pointer style appropriate for precise rectangular selection, such as selecting a portion of an image or multiple lines of text.
- [grabIdle](grabidle.md): The pointer style appropriate to indicate that dragging to reposition content within specific bounds, such as panning a large image, is possible.
- [grabActive](grabactive.md): The pointer style appropriate for actively dragging to reposition content within specific bounds, such as panning a large image.
- [link](link.md): The pointer style appropriate for content opens a URL link to a webpage, document, or other item when clicked.
- [zoomIn](zoomin.md): The pointer style appropriate to indicate that the content can be zoomed in.
- [zoomOut](zoomout.md): The pointer style appropriate to indicate that the content can be zoomed out.
- [frameResize(position:directions:)](frameresize%28position_directions_%29.md): The pointer style for resizing a rectangular frame from a specific edge or corner.
- [columnResize(directions:)](columnresize%28directions_%29.md): The pointer style for resizing a column, or vertical division.
- [rowResize(directions:)](rowresize%28directions_%29.md): The pointer style for resizing a row, or horizontal division.
