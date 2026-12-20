> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/textfieldstyle/squareborder

# squareBorder

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** macOS 10.15+ (deprecated in 27.3)

A text field style with a system-defined square border.

> Use \`textFieldStyle(.bordered)\` instead. As of macOS 26, text fields no longer have a rectangular border.

## Declaration

```swift
@export(implementation) static var squareBorder: SquareBorderTextFieldStyle { get }
```

<a id="discussion"></a>

## Discussion

As of macOS 26, text fields no longer have a rectangular border.

## See Also

### Deprecated

- [roundedBorder](roundedborder.md): Deprecated. Conforms when `Self` is `RoundedBorderTextFieldStyle`. A text field style with a system-defined rounded border.
- [RoundedBorderTextFieldStyle](../roundedbordertextfieldstyle.md): Deprecated. A text field style with a system-defined rounded border.
- [SquareBorderTextFieldStyle](../squarebordertextfieldstyle.md): Deprecated. A text field style with a system-defined square border.
