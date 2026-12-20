> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/font/system(_:design:)

# system(\_:design:)

**Framework:** SwiftUI  
**Kind:** Type Method  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

Gets a system font with the given text style and design.

> Use [system(\_:design:weight:)](system%28__design_weight_%29.md) instead.

## Declaration

```swift
static func system(_ style: Font.TextStyle, design: Font.Design = .default) -> Font
```

## See Also

### Getting system fonts

- [system(\_:design:weight:)](system%28__design_weight_%29.md): Gets a system font that uses the specified style, design, and weight.
- [Font.Design](design.md): A design to use for fonts.
- [Font.TextStyle](textstyle.md): A dynamic text style to use for fonts.
- [Font.Weight](weight.md): A weight to use for fonts.
- [system(size:weight:design:)](system%28size_weight_design_%29-697b2.md): Specifies a system font to use, along with the style, weight, and any design parameters you want applied to the text.
- [system(size:weight:design:)](system%28size_weight_design_%29-73a88.md): Deprecated. Specifies a system font to use, along with the style, weight, and any design parameters you want applied to the text.
