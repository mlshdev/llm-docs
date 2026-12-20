> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/arrangementview/init(primary:secondary:)

# init(primary:secondary:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

Creates an arrangement view with a primary and secondary view.

## Declaration

```swift
nonisolated init(@ContentBuilder primary: () -> Primary, @ContentBuilder secondary: () -> Secondary)
```

## Parameters

- `primary`: The view to display as the primary content in the arrangement.
- `secondary`: The view to display as the secondary content in the arrangement.

<a id="discussion"></a>

## Discussion

Use this initializer to create an arrangement view that lays out two pieces of content. The arrangement view adapts the layout of the primary and secondary views based on the context, including size class and hardware features.

By default, the arrangement view uses an automatic style, which resolves to a split arrangement. Use the [arrangementViewStyle(\_:)](../view/arrangementviewstyle%28__%29.md) modifier to specify how the views are arranged:

```swift
ArrangementView {
    PhotosView()
} secondary: {
    PhotosDetailPanelView()
}
.arrangementViewStyle(.split)
```

## See Also

### Creating an arrangement view

- [init(\_:)](init%28__%29.md): Conforms when `Primary` is `ArrangementViewStyleConfiguration.Primary` and `Secondary` is `ArrangementViewStyleConfiguration.Secondary`. Creates an arrangement view from a style configuration.
- [ArrangementViewStyleConfiguration](../arrangementviewstyleconfiguration.md): The properties of an arrangement view you provide to create a custom style.
