> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/reservedregion/kind-swift.struct/occlusion

# occlusion

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

A region that covers part of your view.

## Declaration

```swift
static var occlusion: ReservedRegion.Kind { get }
```

<a id="discussion"></a>

## Discussion

An occlusion region is an area where an element, such as the Dynamic Island, a camera, or window controls, cover your content. Place important views and controls outside this area so people can see and use them.

## See Also

### Getting reserved region kinds

- [division](division.md): A region that splits your view into separate parts.
