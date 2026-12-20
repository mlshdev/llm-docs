> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/reservedregion/kind-swift.property

# kind

**Framework:** SwiftUI  
**Kind:** Instance Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The kind of the region.

## Declaration

```swift
var kind: ReservedRegion.Kind { get }
```

<a id="discussion"></a>

## Discussion

The kind tells you how to respond to the region. Place your content outside an [occlusion](kind-swift.struct/occlusion.md) region, and arrange it on both sides of a [division](kind-swift.struct/division.md) region.

## See Also

### Getting the region’s identity and kind

- [id](id-swift.property.md): The identifier of the region.
- [ReservedRegion.ID](id-swift.struct.md): An identifier for a reserved region.
- [ReservedRegion.Kind](kind-swift.struct.md): A kind of reserved region.
