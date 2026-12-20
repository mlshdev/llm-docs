> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/spatialtapgesture/init(count:coordinatespace:)-1b85g

# init(count:coordinateSpace:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 16.0+ (deprecated in 27.3) · iPadOS 16.0+ (deprecated in 27.3) · Mac Catalyst 16.0+ (deprecated in 27.3) · macOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 9.0+ (deprecated in 27.3)

Creates a tap gesture with the number of required taps and the coordinate space of the gesture’s location.

> Use [init(count:coordinateSpace:)](init%28count_coordinatespace_%29-75s7q.md) instead.

## Declaration

```swift
nonisolated init(count: Int = 1, coordinateSpace: CoordinateSpace = .local)
```

## Parameters

- `count`: The required number of taps to complete the tap gesture.
- `coordinateSpace`: The coordinate space of the tap gesture’s location.

## See Also

### Creating a spatial tap gesture

- [init(count:coordinateSpace3D:)](init%28count_coordinatespace3d_%29.md): Creates a tap gesture with the number of required taps and the coordinate space of the gesture’s location.
- [init(count:coordinateSpace:inputKinds:)](init%28count_coordinatespace_inputkinds_%29.md): Creates a tap gesture with the number of required taps, the coordinate space of the gesture’s location, and the input kinds the gesture recognizes.
- [coordinateSpace](coordinatespace.md): The coordinate space in which to receive location values.
- [count](count.md): The required number of tap events.
- [init(count:coordinateSpace:)](init%28count_coordinatespace_%29-75s7q.md): Creates a tap gesture with the number of required taps and the coordinate space of the gesture’s location.
- [init(count:coordinateSpace:)](init%28count_coordinatespace_%29.md): Creates a tap gesture with the number of required taps and the coordinate space of the gesture’s location.
