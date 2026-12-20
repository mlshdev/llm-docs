> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/draggable(_:containernamespace:preview:)

# draggable(\_:containerNamespace:preview:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+

Activates this view as the source of a drag and drop operation with a custom preview, preserving the identifier of the dragged item.

## Declaration

```swift
nonisolated func draggable<Item, Preview>(_ item: @autoclosure @escaping () -> Item, containerNamespace: Namespace.ID, @ContentBuilder preview: () -> Preview) -> some View where Item : Transferable, Item : Identifiable, Preview : View, Item.ID : Sendable

```

## Parameters

- `item`: The item to drag.
- `containerNamespace`: A namespace of the associated drag container. Use it to distinguish between multiple drag containers.
- `preview`: A view to use as the source for the dragging preview, after the drag operation begins.

<a id="return-value"></a>

## Return Value

A view that activates this view as the source of a drag and drop operation, beginning with user gesture input.

<a id="discussion"></a>

## Discussion

This modifier behaves like [draggable(\_:containerNamespace:)](draggable%28__containernamespace_%29.md), except that a rendering of `preview` is used as the preview image instead of a rendering of this view. The preview is centered over the source view.

```swift
@Namespace private var bookshelf

ForEach(books) { book in
    BookRow(book)
        .draggable(book, containerNamespace: bookshelf) {
            BookCover(book)
        }
}
```

## See Also

### Drag and drop

- [dragConfiguration(\_:)](dragconfiguration%28__%29.md): Configures a drag session.
- [dragContainer(for:in:\_:)](dragcontainer%28for_in___%29.md): A container with draggable views where the drag payload is based on multiple identifiers of dragged items.
- [dragContainer(for:itemID:in:\_:)](dragcontainer%28for_itemid_in___%29.md): A container with draggable views.
- [dragContainerSelection(\_:containerNamespace:)](dragcontainerselection%28__containernamespace_%29.md): Provides multiple item selection support for drag containers.
- [dragPreviewsFormation(\_:)](dragpreviewsformation%28__%29.md): Describes the way dragged previews are visually composed.
- [draggable(\_:)](draggable%28__%29.md): Activates this view as the source of a drag and drop operation, preserving the identifier of the dragged item.
- [draggable(\_:preview:)](draggable%28__preview_%29.md): Activates this view as the source of a drag and drop operation with a custom preview, preserving the identifier of the dragged item.
- [draggable(\_:containerNamespace:)](draggable%28__containernamespace_%29.md): Activates this view as the source of a drag and drop operation, preserving the identifier of the dragged item.
- [draggable(\_:containerNamespace:\_:)](draggable%28__containernamespace___%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional identifiable payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:id:containerNamespace:\_:)](draggable%28__id_containernamespace___%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:id:item:containerNamespace:)](draggable%28__id_item_containernamespace_%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:item:containerNamespace:)](draggable%28__item_containernamespace_%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional identifiable payload and specify the namespace of the drag container this view belongs to.
- [draggable(containerItemID:containerNamespace:)](draggable%28containeritemid_containernamespace_%29.md): Inside a drag container, activates this view as the source of a drag and drop operation. Supports lazy drag containers.
- [dropConfiguration(\_:)](dropconfiguration%28__%29.md): Configures a drop session.
- [dropDestination(for:isEnabled:action:)](dropdestination%28for_isenabled_action_%29.md): Defines the destination of a drag and drop operation that provides a drop operation proposal and handles the dropped content with a closure that you specify.
