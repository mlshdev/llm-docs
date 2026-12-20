> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/navigationview

# NavigationView

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 7.0+ (deprecated in 27.3)

A view for presenting a stack of views that represents a visible path in a navigation hierarchy.

> Use [NavigationStack](navigationstack.md) and [NavigationSplitView](navigationsplitview.md) instead. For more information, see [Migrating to new navigation types](migrating-to-new-navigation-types.md).

## Declaration

```swift
nonisolated struct NavigationView<Content> where Content : View
```

## Mentioned In

- [Migrating to new navigation types](migrating-to-new-navigation-types.md)
- [Picking container views for your content](picking-container-views-for-your-content.md)

<a id="overview"></a>

## Overview

Use a `NavigationView` to create a navigation-based app in which the user can traverse a collection of views. Users navigate to a destination view by selecting a [NavigationLink](navigationlink.md) that you provide. On iPadOS and macOS, the destination content appears in the next column. Other platforms push a new view onto the stack, and enable removing items from the stack with platform-specific controls, like a Back button or a swipe gesture.

![A diagram showing a multicolumn navigation view on macOS, and a stack of views on iOS.](https://developer.apple.com/images/com.apple.SwiftUI/NavigationView-1@2x.png)

Use the [init(content:)](navigationview/init%28content_%29.md) initializer to create a navigation view that directly associates navigation links and their destination views:

```swift
NavigationView {
    List(model.notes) { note in
        NavigationLink(note.title, destination: NoteEditor(id: note.id))
    }
    Text("Select a Note")
}
```

Style a navigation view by modifying it with the [navigationViewStyle(\_:)](view/navigationviewstyle%28__%29.md) view modifier. Use other modifiers, like [navigationTitle(\_:)](https://developer.apple.com/documentation/swiftui/view/navigationtitle%28_:%29-avgj), on views presented by the navigation view to customize the navigation interface for the presented view.

## Topics

### Creating a navigation view

- [init(content:)](navigationview/init%28content_%29.md): Deprecated. Creates a destination-based navigation view.

### Styling navigation views

- [navigationViewStyle(\_:)](view/navigationviewstyle%28__%29.md): Deprecated. Sets the style for navigation views within this view.
- [NavigationViewStyle](navigationviewstyle.md): Deprecated. A specification for the appearance and interaction of a navigation view.

## Relationships

### Conforms To

- [View](view.md)

## See Also

### Presenting views in columns

- [Bringing robust navigation structure to your SwiftUI app](bringing-robust-navigation-structure-to-your-swiftui-app.md): Use navigation links, stacks, destinations, and paths to provide a streamlined experience for all platforms, as well as behaviors such as deep linking and state restoration.
- [Migrating to new navigation types](migrating-to-new-navigation-types.md): Improve navigation behavior in your app by replacing navigation views with navigation stacks and navigation split views.
- [NavigationSplitView](navigationsplitview.md): A view that presents views in two or three columns, where selections in leading columns control presentations in subsequent columns.
- [navigationSplitViewStyle(\_:)](view/navigationsplitviewstyle%28__%29.md): Sets the style for navigation split views within this view.
- [navigationSplitViewColumnWidth(\_:)](view/navigationsplitviewcolumnwidth%28__%29.md): Sets a fixed, preferred width for the column containing this view.
- [navigationSplitViewColumnWidth(min:ideal:max:)](view/navigationsplitviewcolumnwidth%28min_ideal_max_%29.md): Sets a flexible, preferred width for the column containing this view.
- [NavigationSplitViewVisibility](navigationsplitviewvisibility.md): The visibility of the leading columns in a navigation split view.
- [NavigationLink](navigationlink.md): A view that controls a navigation presentation.
