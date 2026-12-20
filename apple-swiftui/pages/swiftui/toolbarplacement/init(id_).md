> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/toolbarplacement/init(id:)

# init(id:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** macOS 13.0+ (deprecated in 14.0)

Creates a custom accessory bar placement.

> Use [init(id:)](init%28id_%29.md) instead.

## Declaration

```swift
init<ID>(id: ID) where ID : Hashable
```

## See Also

### Getting placements

- [automatic](automatic.md): The primary toolbar.
- [accessoryBar(id:)](accessorybar%28id_%29.md): Creates a unique accessory bar placement.
- [bottomBar](bottombar.md): The bottom toolbar of an app.
- [bottomOrnament](bottomornament.md): The bottom ornament of an app.
- [navigationBar](navigationbar.md): The navigation bar of an app.
- [tabBar](tabbar.md): The tab bar of an app.
- [windowToolbar](windowtoolbar.md): The placement for the containing window’s toolbar, sometimes referred to as the titlebar.
