> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/backgroundtask/apprefresh

# appRefresh

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** watchOS 9.0+

A task that updates your app’s state in the background.

> Use appRefresh(\_ identifier: String)

## Declaration

```swift
static var appRefresh: BackgroundTask<String?, Void> { get }
```

## See Also

### Refreshing the app

- [appRefresh(\_:)](apprefresh%28__%29.md): A task that updates your app’s state in the background for a matching identifier.
