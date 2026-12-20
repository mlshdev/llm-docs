> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/reservedregion/kind-swift.struct/division

# division

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

A region that splits your view into separate parts.

## Declaration

```swift
static var division: ReservedRegion.Kind { get }
```

<a id="discussion"></a>

## Discussion

A division region is an area, such as the fold of iPhone Duo, that splits your view. Place your content on both sides of the region instead of across it.

## See Also

### Getting reserved region kinds

- [occlusion](occlusion.md): A region that covers part of your view.
