> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/environmentvalues/presentationmode

# presentationMode

**Framework:** SwiftUI  
**Kind:** Instance Property  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

A binding to the current presentation mode of the view associated with this environment.

> Use [isPresented](ispresented.md) or [dismiss](dismiss.md) instead.

## Declaration

```swift
var presentationMode: Binding<PresentationMode> { get }
```

## See Also

### Deprecated properties

- [accessibilityShowButtonShapes](accessibilityshowbuttonshapes.md): Deprecated. Whether the system preference for Show Button Shapes is enabled.
- [complicationRenderingMode](complicationrenderingmode.md): Deprecated. The complication rendering mode for the current environment.
- [controlActiveState](controlactivestate.md): Deprecated. The active appearance expected of controls in a window.
- [disableAutocorrection](disableautocorrection.md): Deprecated. A Boolean value that determines whether the view hierarchy has auto-correction enabled.
- [PresentationMode](../presentationmode.md): Deprecated. An indication whether a view is currently presented by another view.
- [sizeCategory](sizecategory.md): Deprecated. The size of content.
- [imagePlaygroundPersonalizationPolicy](imageplaygroundpersonalizationpolicy.md): Deprecated.
