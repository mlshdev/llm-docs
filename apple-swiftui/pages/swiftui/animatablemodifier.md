> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/animatablemodifier

# AnimatableModifier

**Framework:** SwiftUI  
**Kind:** Protocol  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

A modifier that can create another modifier with animation.

> Use [Animatable](animatable.md) instead.

## Declaration

```swift
protocol AnimatableModifier : Animatable, ViewModifier
```

## Relationships

### Inherits From

- [Animatable](animatable.md)
- [ViewModifier](viewmodifier.md)

## See Also

### Making data animatable

- [Animatable](animatable.md): A type that describes how to animate a property of a view.
- [AnimatableValues](animatablevalues.md)
- [AnimatablePair](animatablepair.md): A pair of animatable values, which is itself animatable.
- [VectorArithmetic](vectorarithmetic.md): A type that can serve as the animatable data of an animatable type.
- [EmptyAnimatableData](emptyanimatabledata.md): An empty type for animatable data.
