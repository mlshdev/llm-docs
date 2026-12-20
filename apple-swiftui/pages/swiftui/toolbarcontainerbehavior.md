> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/toolbarcontainerbehavior

# ToolbarContainerBehavior

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

Whether a container acts as a toolbar container, reading the toolbar content of its child views and placing that content into its own bar.

## Declaration

```swift
struct ToolbarContainerBehavior
```

<a id="overview"></a>

## Overview

For example, if your app has a split view where the detail column has multiple child `NavigationStack`s, set the `toolbarContainerBehavior` to `.local` on each stack so that each one renders its own toolbar, instead of their toolbar content being rendered in a single toolbar managed by the split view.

## Topics

### Type Properties

- [automatic](toolbarcontainerbehavior/automatic.md): The system decides whether this container renders the toolbar, or whether its toolbar content integrates into a parent container’s bar.
- [local](toolbarcontainerbehavior/local.md): This container reads the toolbar content of its child views and always renders the content as a distinct bar in this container.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Configuring toolbar container behavior

- [toolbarContainerBehavior(\_:)](view/toolbarcontainerbehavior%28__%29.md): Whether the container this modifier is applied to acts as a toolbar container, reading the toolbar content of its child views and placing that content into its own bar.
