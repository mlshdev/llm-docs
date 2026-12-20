> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/toolbarplacement/automatic

# automatic

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 16.0+ · iPadOS 16.0+ · Mac Catalyst 16.0+ · macOS 13.0+ · tvOS 16.0+ · visionOS 1.0+ · watchOS 9.0+

The primary toolbar.

## Declaration

```swift
static var automatic: ToolbarPlacement { get }
```

<a id="discussion"></a>

## Discussion

Depending on the context, this may refer to the navigation bar of an app on iOS, or watchOS, the tab bar of an app on tvOS, or the window toolbar / window titlebar of an app on macOS.

## See Also

### Getting placements

- [accessoryBar(id:)](accessorybar%28id_%29.md): Creates a unique accessory bar placement.
- [bottomBar](bottombar.md): The bottom toolbar of an app.
- [bottomOrnament](bottomornament.md): The bottom ornament of an app.
- [navigationBar](navigationbar.md): The navigation bar of an app.
- [tabBar](tabbar.md): The tab bar of an app.
- [windowToolbar](windowtoolbar.md): The placement for the containing window’s toolbar, sometimes referred to as the titlebar.
- [init(id:)](init%28id_%29.md): Deprecated. Creates a custom accessory bar placement.
