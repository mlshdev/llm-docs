> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/contentsizecategory

# ContentSizeCategory

**Framework:** SwiftUI  
**Kind:** Enumeration  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

The sizes that you can specify for content.

> Use [DynamicTypeSize](dynamictypesize.md) instead.

## Declaration

```swift
enum ContentSizeCategory
```

## Topics

### Content size categories

- [ContentSizeCategory.accessibilityExtraExtraExtraLarge](contentsizecategory/accessibilityextraextraextralarge.md): Deprecated.
- [ContentSizeCategory.accessibilityExtraExtraLarge](contentsizecategory/accessibilityextraextralarge.md): Deprecated.
- [ContentSizeCategory.accessibilityExtraLarge](contentsizecategory/accessibilityextralarge.md): Deprecated.
- [ContentSizeCategory.accessibilityLarge](contentsizecategory/accessibilitylarge.md): Deprecated.
- [ContentSizeCategory.accessibilityMedium](contentsizecategory/accessibilitymedium.md): Deprecated.
- [ContentSizeCategory.extraExtraExtraLarge](contentsizecategory/extraextraextralarge.md): Deprecated.
- [ContentSizeCategory.extraExtraLarge](contentsizecategory/extraextralarge.md): Deprecated.
- [ContentSizeCategory.extraLarge](contentsizecategory/extralarge.md): Deprecated.
- [ContentSizeCategory.extraSmall](contentsizecategory/extrasmall.md): Deprecated.
- [ContentSizeCategory.large](contentsizecategory/large.md): Deprecated.
- [ContentSizeCategory.medium](contentsizecategory/medium.md): Deprecated.
- [ContentSizeCategory.small](contentsizecategory/small.md): Deprecated.

### Creating a size category

- [init(\_:)](contentsizecategory/init%28__%29.md): Create a size category from its UIContentSizeCategory equivalent.

### Comparing content size categories

- [isAccessibilityCategory](contentsizecategory/isaccessibilitycategory.md): Deprecated. A Boolean value indicating whether the content size category is one that is associated with accessibility.

### Operators

- [\<(\_:\_:)](contentsizecategory/_%28____%29-1iyos.md): Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.
- [\>(\_:\_:)](contentsizecategory/_%28____%29-61nui.md): Returns a Boolean value indicating whether the value of the first argument is greater than that of the second argument.
- [\<=(\_:\_:)](contentsizecategory/_=%28____%29-3lvd8.md): Returns a Boolean value indicating whether the value of the first argument is less than or equal to that of the second argument.
- [\>=(\_:\_:)](contentsizecategory/_=%28____%29-3tkt4.md): Returns a Boolean value indicating whether the value of the first argument is greater than or equal to that of the second argument.

## Relationships

### Conforms To

- [CaseIterable](https://developer.apple.com/documentation/swift/caseiterable)
- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Adjusting text size

- [textScale(\_:isEnabled:)](view/textscale%28__isenabled_%29.md): Applies a text scale to text in the view.
- [dynamicTypeSize(\_:)](view/dynamictypesize%28__%29.md): Sets the Dynamic Type size within the view to the given value.
- [dynamicTypeSize](environmentvalues/dynamictypesize.md): The current Dynamic Type size.
- [DynamicTypeSize](dynamictypesize.md): A Dynamic Type size, which specifies how large scalable content should be.
- [ScaledMetric](scaledmetric.md): A dynamic property that scales a numeric value.
- [TextVariantPreference](textvariantpreference.md): A protocol for controlling the size variant of text views.
- [FixedTextVariant](fixedtextvariant.md): The default text variant preference that chooses the largest available variant.
- [SizeDependentTextVariant](sizedependenttextvariant.md): The size dependent variant preference allows the text to take the available space into account when choosing the variant to display.
