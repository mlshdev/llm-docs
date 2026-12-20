> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/customizabletoolbarcontent/defaultcustomization()

# defaultCustomization()

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 16.0+ (deprecated in 16.0) · iPadOS 16.0+ (deprecated in 16.0) · Mac Catalyst 16.0+ (deprecated in 16.0) · macOS 13.0+ (deprecated in 13.0) · tvOS 16.0+ (deprecated in 16.0) · visionOS 1.0+ · watchOS 9.0+ (deprecated in 9.0)

Configures customizable toolbar content with the default visibility and options.

> Please provide either a visibility or customization options

## Declaration

```swift
func defaultCustomization() -> some CustomizableToolbarContent

```

<a id="discussion"></a>

## Discussion

Use the [defaultCustomization(\_:options:)](defaultcustomization%28__options_%29.md) modifier providing either a `defaultVisibility` or `options` instead.

## See Also

### Using default options

- [defaultCustomization(\_:options:)](defaultcustomization%28__options_%29.md): Configures the way customizable toolbar items with the default behavior behave.
