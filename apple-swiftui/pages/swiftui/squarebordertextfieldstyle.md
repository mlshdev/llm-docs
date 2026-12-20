> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/squarebordertextfieldstyle

# SquareBorderTextFieldStyle

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** macOS 10.15+ (deprecated in 27.3)

A text field style with a system-defined square border.

> Use BorderedTextField instead. As of macOS 26, text fields no longer have a rectangular border.

## Declaration

```swift
struct SquareBorderTextFieldStyle
```

<a id="overview"></a>

## Overview

You can also use [squareBorder](textfieldstyle/squareborder.md) to construct this style.

## Topics

### Creating the text field style

- [init()](squarebordertextfieldstyle/init%28%29.md): Deprecated.

## Relationships

### Conforms To

- [TextFieldStyle](textfieldstyle.md)

## See Also

### Deprecated

- [roundedBorder](textfieldstyle/roundedborder.md): Deprecated. Conforms when `Self` is `RoundedBorderTextFieldStyle`. A text field style with a system-defined rounded border.
- [squareBorder](textfieldstyle/squareborder.md): Deprecated. Conforms when `Self` is `SquareBorderTextFieldStyle`. A text field style with a system-defined square border.
- [RoundedBorderTextFieldStyle](roundedbordertextfieldstyle.md): Deprecated. A text field style with a system-defined rounded border.
