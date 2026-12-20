> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/draggable(_:preview:)

# draggable(\_:preview:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+

Activates this view as the source of a drag and drop operation with a custom preview, preserving the identifier of the dragged item.

## Declaration

```swift
nonisolated func draggable<Item, Preview>(_ item: @autoclosure @escaping () -> Item, @ContentBuilder preview: () -> Preview) -> some View where Item : Transferable, Item : Identifiable, Preview : View, Item.ID : Sendable

```

## Parameters

- `item`: The item to drag.
- `preview`: A view to use as the source for the dragging preview, after the drag operation begins.

<a id="return-value"></a>

## Return Value

A view that activates this view as the source of a drag and drop operation, beginning with user gesture input.

## Mentioned In

- [Making a view into a drag source](../making-a-view-into-a-drag-source.md)

<a id="discussion"></a>

## Discussion

This modifier behaves like [draggable(\_:)](draggable%28__%29.md), except that a rendering of `preview` is used as the preview image instead of a rendering of this view. The preview is centered over the source view.

```swift
ForEach(books) { book in
    BookRow(book)
        .draggable(book) {
            BookCover(book)
        }
}
```

## See Also

### Moving transferable items

- [draggable(\_:)](draggable%28__%29.md): Activates this view as the source of a drag and drop operation, preserving the identifier of the dragged item.
- [draggable(\_:containerNamespace:\_:)](draggable%28__containernamespace___%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional identifiable payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:id:containerNamespace:\_:)](draggable%28__id_containernamespace___%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:id:item:containerNamespace:)](draggable%28__id_item_containernamespace_%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:item:containerNamespace:)](draggable%28__item_containernamespace_%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional identifiable payload and specify the namespace of the drag container this view belongs to.
- [draggable(containerItemID:containerNamespace:)](draggable%28containeritemid_containernamespace_%29.md): Inside a drag container, activates this view as the source of a drag and drop operation. Supports lazy drag containers.
