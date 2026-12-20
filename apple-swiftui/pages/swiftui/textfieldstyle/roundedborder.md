> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/textfieldstyle/roundedborder

# roundedBorder

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · visionOS 1.0+

A text field style with a system-defined rounded border.

> Use \`textFieldStyle(.bordered)\` with \`textInputBorderShape(.roundedRectangle)\`

## Declaration

```swift
@export(implementation) static var roundedBorder: RoundedBorderTextFieldStyle { get }
```

<a id="discussion"></a>

## Discussion

Use [textFieldStyle(\_:)](../view/textfieldstyle%28__%29.md) to apply the [bordered](bordered.md) style with [textInputBorderShape(\_:)](../view/textinputbordershape%28__%29.md) to apply the [roundedRectangle](../textinputbordershape/roundedrectangle.md) shape instead.

## See Also

### Deprecated

- [squareBorder](squareborder.md): Deprecated. Conforms when `Self` is `SquareBorderTextFieldStyle`. A text field style with a system-defined square border.
- [RoundedBorderTextFieldStyle](../roundedbordertextfieldstyle.md): Deprecated. A text field style with a system-defined rounded border.
- [SquareBorderTextFieldStyle](../squarebordertextfieldstyle.md): Deprecated. A text field style with a system-defined square border.
