> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/draggable(_:containernamespace:)

# draggable(\_:containerNamespace:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+

Activates this view as the source of a drag and drop operation, preserving the identifier of the dragged item.

## Declaration

```swift
nonisolated func draggable<Item>(_ item: @autoclosure @escaping () -> Item, containerNamespace: Namespace.ID) -> some View where Item : Transferable, Item : Identifiable, Item.ID : Sendable

```

## Parameters

- `item`: The item to drag.
- `containerNamespace`: A namespace of the associated drag container. Use it to distinguish between multiple drag containers.

<a id="return-value"></a>

## Return Value

A view that activates this view as the source of a drag and drop operation, beginning with user gesture input.

<a id="discussion"></a>

## Discussion

Applying the `draggable(_:containerNamespace:)` modifier adds the appropriate gestures for drag and drop to this view. When a drag operation begins, a rendering of this view is generated and used as the preview image.

Because the item conforms to `Identifiable`, SwiftUI stores its identifier in the drag session. Drop destinations in the same app read it through [draggedItemIDs(for:)](../dropsession/localsession-swift.struct/draggeditemids%28for_%29.md), and an enclosing [dragContainer(for:in:\_:)](dragcontainer%28for_in___%29.md) uses it to identify this item.

```swift
@Namespace private var bookshelf

ForEach(books) { book in
    BookRow(book)
        .draggable(book, containerNamespace: bookshelf)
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
- [draggable(\_:containerNamespace:preview:)](draggable%28__containernamespace_preview_%29.md): Activates this view as the source of a drag and drop operation with a custom preview, preserving the identifier of the dragged item.
- [draggable(\_:containerNamespace:\_:)](draggable%28__containernamespace___%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional identifiable payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:id:containerNamespace:\_:)](draggable%28__id_containernamespace___%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:id:item:containerNamespace:)](draggable%28__id_item_containernamespace_%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional payload and specify the namespace of the drag container this view belongs to.
- [draggable(\_:item:containerNamespace:)](draggable%28__item_containernamespace_%29.md): Activates this view as the source of a drag and drop operation, allowing to provide optional identifiable payload and specify the namespace of the drag container this view belongs to.
- [draggable(containerItemID:containerNamespace:)](draggable%28containeritemid_containernamespace_%29.md): Inside a drag container, activates this view as the source of a drag and drop operation. Supports lazy drag containers.
- [dropConfiguration(\_:)](dropconfiguration%28__%29.md): Configures a drop session.
- [dropDestination(for:isEnabled:action:)](dropdestination%28for_isenabled_action_%29.md): Defines the destination of a drag and drop operation that provides a drop operation proposal and handles the dropped content with a closure that you specify.
