> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/arrangementview/init(_:)

# init(\_:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

Creates an arrangement view from a style configuration.

## Declaration

```swift
nonisolated init(_ configuration: ArrangementViewStyleConfiguration)
```

## Parameters

- `configuration`: The style configuration to use.

<a id="discussion"></a>

## Discussion

Use this initializer to implement a custom [ArrangementViewStyle](../arrangementviewstyle.md) that composes another arrangement view. Your style can apply its customizations, such as appearance or layout adjustments, while deferring the arrangement of primary and secondary content to the arrangement view:

```swift
struct CustomArrangementViewStyle: ArrangementViewStyle {
    func makeBody(configuration: Configuration) -> some View {
        ArrangementView(configuration)
            .font(.callout)
            .tint(customTint)
    }
}
```

## See Also

### Creating an arrangement view

- [init(primary:secondary:)](init%28primary_secondary_%29.md): Creates an arrangement view with a primary and secondary view.
- [ArrangementViewStyleConfiguration](../arrangementviewstyleconfiguration.md): The properties of an arrangement view you provide to create a custom style.
