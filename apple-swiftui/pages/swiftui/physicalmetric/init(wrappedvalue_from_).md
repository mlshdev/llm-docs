> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/physicalmetric/init(wrappedvalue:from:)

# init(wrappedValue:from:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** visionOS 1.0+

Creates a value that maps the specified point, whose dimensions are specified in physical length measurements in the given unit, to the corresponding value in points in the associated scene.

## Declaration

```swift
init(wrappedValue point: CGPoint, from unit: UnitLength) where Value == CGPoint
```
