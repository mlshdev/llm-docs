> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/contentmarginguide/container

# container

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The margins of the container the view is in.

## Declaration

```swift
static var container: ContentMarginGuide { get }
```

<a id="discussion"></a>

## Discussion

These margins are the default spacing to use when laying out content in a view. The value depends on the platform, the size of the container, and the position of the view within it.

This guide vends the system layout margins, which range from 16 to 20 points on iPhone and are larger on platforms like tvOS. On iPhone Duo, the margin can also be asymmetric, applying different values on each side of the device when next to a vertical bar. Apply or read the guide instead of writing these values into your layout.
