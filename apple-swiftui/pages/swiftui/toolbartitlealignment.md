> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/toolbartitlealignment

# ToolbarTitleAlignment

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 27.2+ · iPadOS 27.2+ · Mac Catalyst 27.2+ · macOS 27.2+ · tvOS 27.2+ · visionOS 27.2+ · watchOS 27.2+

A preferred alignment for a navigation bar’s title.

## Declaration

```swift
struct ToolbarTitleAlignment
```

<a id="overview"></a>

## Overview

Use values of this type with the [toolbarTitleAlignment(\_:)](view/toolbartitlealignment%28__%29.md) modifier to override the title alignment the system would use.

```swift
NavigationStack {
    ContentView()
        .navigationTitle("Library")
        .toolbarTitleAlignment(.center)
}
```

To read the alignment the system actually used, see [toolbarTitleAlignment](environmentvalues/toolbartitlealignment.md).

## Topics

### Getting title alignment options

- [automatic](toolbartitlealignment/automatic.md): The system determines the alignment.
- [center](toolbartitlealignment/center.md): The title is center-aligned.
- [leading](toolbartitlealignment/leading.md): The title is leading-aligned.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Configuring the toolbar title display

- [toolbarTitleDisplayMode(\_:)](view/toolbartitledisplaymode%28__%29.md): Configures the toolbar title display mode for this view.
- [ToolbarTitleDisplayMode](toolbartitledisplaymode.md): A type that defines the behavior of title of a toolbar.
- [toolbarTitleAlignment(\_:)](view/toolbartitlealignment%28__%29.md): Sets the preferred alignment of the navigation bar’s title.
