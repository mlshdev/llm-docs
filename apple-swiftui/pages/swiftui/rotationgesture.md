> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/rotationgesture

# RotationGesture

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3)

A gesture that recognizes a rotation motion and tracks the angle of the rotation.

> Use [RotateGesture](rotategesture.md) instead.

## Declaration

```swift
nonisolated struct RotationGesture
```

## Topics

### Creating the gesture

- [init(minimumAngleDelta:)](rotationgesture/init%28minimumangledelta_%29.md): Deprecated. Creates a rotation gesture with a minimum delta for the gesture to start.
- [minimumAngleDelta](rotationgesture/minimumangledelta.md): Deprecated. The minimum delta required before the gesture succeeds.

## Relationships

### Conforms To

- [Gesture](gesture.md)

## See Also

### Deprecated

- [MagnificationGesture](magnificationgesture.md): Deprecated. A gesture that recognizes a magnification motion and tracks the amount of magnification.
- [onTapGesture(count:coordinateSpace:perform:)](view/ontapgesture%28count_coordinatespace_perform_%29.md): Adds an action to perform when this view recognizes a tap gesture, and provides the action with the location of the interaction.
