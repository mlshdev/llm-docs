> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/reservedregion/id-swift.property

# id

**Framework:** SwiftUI  
**Kind:** Instance Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The identifier of the region.

## Declaration

```swift
var id: ReservedRegion.ID { get }
```

<a id="discussion"></a>

## Discussion

Use the identifier to tell whether a region you saw in an earlier query is still there or is a different region.

## See Also

### Getting the region’s identity and kind

- [ReservedRegion.ID](id-swift.struct.md): An identifier for a reserved region.
- [kind](kind-swift.property.md): The kind of the region.
- [ReservedRegion.Kind](kind-swift.struct.md): A kind of reserved region.
