> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/magnificationgesture

# MagnificationGesture

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3)

A gesture that recognizes a magnification motion and tracks the amount of magnification.

> Use [MagnifyGesture](magnifygesture.md) instead.

## Declaration

```swift
nonisolated struct MagnificationGesture
```

## Topics

### Creating the gesture

- [init(minimumScaleDelta:)](magnificationgesture/init%28minimumscaledelta_%29.md): Deprecated. Creates a magnification gesture with a given minimum delta for the gesture to start.
- [minimumScaleDelta](magnificationgesture/minimumscaledelta.md): Deprecated. The minimum required delta before the gesture starts.

## Relationships

### Conforms To

- [Gesture](gesture.md)

## See Also

### Deprecated

- [RotationGesture](rotationgesture.md): Deprecated. A gesture that recognizes a rotation motion and tracks the angle of the rotation.
- [onTapGesture(count:coordinateSpace:perform:)](view/ontapgesture%28count_coordinatespace_perform_%29.md): Adds an action to perform when this view recognizes a tap gesture, and provides the action with the location of the interaction.
