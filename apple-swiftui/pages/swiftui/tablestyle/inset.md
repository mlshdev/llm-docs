> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/tablestyle/inset

# inset

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 16.0+ · iPadOS 16.0+ · Mac Catalyst 16.0+ · macOS 12.0+ · visionOS 1.0+

The table style that describes the behavior and appearance of a table with its content and selection inset from the table edges.

## Declaration

```swift
@MainActor @export(implementation) @preconcurrency static var inset: InsetTableStyle { get }
```

<a id="discussion"></a>

## Discussion

To customize whether the rows of the table should alternate their backgrounds, use [alternatingRowBackgrounds(\_:)](../view/alternatingrowbackgrounds%28__%29.md).

## See Also

### Getting built-in table styles

- [automatic](automatic.md): Conforms when `Self` is `AutomaticTableStyle`. The default table style in the current context.
- [bordered](bordered.md): Conforms when `Self` is `BorderedTableStyle`. The table style that describes the behavior and appearance of a table with standard border.
- [inset(alternatesRowBackgrounds:)](inset%28alternatesrowbackgrounds_%29.md): Deprecated. Conforms when `Self` is `InsetTableStyle`. The table style that describes the behavior and appearance of a table with its content and selection inset from the table edges.
- [bordered(alternatesRowBackgrounds:)](bordered%28alternatesrowbackgrounds_%29.md): Deprecated. Conforms when `Self` is `BorderedTableStyle`. The table style that describes the behavior and appearance of a table with standard border.
