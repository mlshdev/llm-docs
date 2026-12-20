> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/sizedependenttextvariant

# SizeDependentTextVariant

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 18.0+ · iPadOS 18.0+ · Mac Catalyst 18.0+ · macOS 15.0+ · tvOS 18.0+ · visionOS 2.0+ · watchOS 11.0+

The size dependent variant preference allows the text to take the available space into account when choosing the variant to display.

## Declaration

```swift
struct SizeDependentTextVariant
```

## Relationships

### Conforms To

- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)
- [TextVariantPreference](textvariantpreference.md)

## See Also

### Adjusting text size

- [textScale(\_:isEnabled:)](view/textscale%28__isenabled_%29.md): Applies a text scale to text in the view.
- [dynamicTypeSize(\_:)](view/dynamictypesize%28__%29.md): Sets the Dynamic Type size within the view to the given value.
- [dynamicTypeSize](environmentvalues/dynamictypesize.md): The current Dynamic Type size.
- [DynamicTypeSize](dynamictypesize.md): A Dynamic Type size, which specifies how large scalable content should be.
- [ScaledMetric](scaledmetric.md): A dynamic property that scales a numeric value.
- [TextVariantPreference](textvariantpreference.md): A protocol for controlling the size variant of text views.
- [FixedTextVariant](fixedtextvariant.md): The default text variant preference that chooses the largest available variant.
- [ContentSizeCategory](contentsizecategory.md): Deprecated. The sizes that you can specify for content.
