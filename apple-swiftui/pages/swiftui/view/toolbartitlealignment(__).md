> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/toolbartitlealignment(_:)

# toolbarTitleAlignment(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.2+ · iPadOS 27.2+ · Mac Catalyst 27.2+

Sets the preferred alignment of the navigation bar’s title.

## Declaration

```swift
nonisolated func toolbarTitleAlignment(_ alignment: ToolbarTitleAlignment) -> some View

```

## Parameters

- `alignment`: The preferred navigation title alignment.

<a id="discussion"></a>

## Discussion

The navigation bar resolves the alignment of its title automatically based on context, and toolbar roles. Use this modifier to override that resolution.

```swift
NavigationStack {
    ContentView()
        .navigationTitle("Library")
        .toolbarTitleAlignment(.center)
}
```

## See Also

### Configuring the toolbar title display

- [toolbarTitleDisplayMode(\_:)](toolbartitledisplaymode%28__%29.md): Configures the toolbar title display mode for this view.
- [ToolbarTitleDisplayMode](../toolbartitledisplaymode.md): A type that defines the behavior of title of a toolbar.
- [ToolbarTitleAlignment](../toolbartitlealignment.md): A preferred alignment for a navigation bar’s title.
