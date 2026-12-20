> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/color/init(nscolor:)

# init(nsColor:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** macOS 12.0+

Creates a color from an AppKit color.

## Declaration

```swift
nonisolated init(nsColor: NSColor)
```

## Parameters

- `nsColor`: An [NSColor](https://developer.apple.com/documentation/appkit/nscolor) instance from which to create a color.

<a id="discussion"></a>

## Discussion

Use this method to create a SwiftUI color from an [NSColor](https://developer.apple.com/documentation/appkit/nscolor) instance. The new color preserves the adaptability of the original. For example, you can create a rectangle using [linkColor](https://developer.apple.com/documentation/appkit/nscolor/linkcolor) to see how the shade adjusts to match the user’s system settings:

```swift
struct Box: View {
    var body: some View {
        Color(nsColor: .linkColor)
            .frame(width: 200, height: 100)
    }
}
```

The `Box` view defined above automatically changes its appearance when the user turns on Dark Mode. With the light and dark appearances placed side by side, you can see the subtle difference in shades:

![A side by side comparison of light and dark appearance screenshots of](https://developer.apple.com/images/com.apple.SwiftUI/Color-init-4@2x.png)

> **Note**

> Use this initializer only if you need to convert an existing [NSColor](https://developer.apple.com/documentation/appkit/nscolor) to a SwiftUI color. Otherwise, create a SwiftUI [Color](../color.md) using an initializer like [init(\_:red:green:blue:opacity:)](init%28__red_green_blue_opacity_%29.md), or use a system color like [blue](../shapestyle/blue.md).

## See Also

### Creating a color from another color

- [init(uiColor:)](init%28uicolor_%29.md): Creates a color from a UIKit color.
- [init(cgColor:)](init%28cgcolor_%29.md): Creates a color from a Core Graphics color.
- [cgColor](cgcolor.md): Deprecated. A Core Graphics representation of the color, if available.
