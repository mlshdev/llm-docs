> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/reservedregion/kind-swift.struct

# ReservedRegion.Kind

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

A kind of reserved region.

## Declaration

```swift
struct Kind
```

<a id="overview"></a>

## Overview

Pass a kind to [reservedRegions(kind:options:layoutDirectionBehavior:)](../geometryproxy/reservedregions%28kind_options_layoutdirectionbehavior_%29.md) to choose which regions you get: [occlusion](kind-swift.struct/occlusion.md) for areas that cover your content, and [division](kind-swift.struct/division.md) for areas that split it. Each [ReservedRegion](../reservedregion.md) also reports its kind in its [kind](kind-swift.property.md) property.

## Topics

### Getting reserved region kinds

- [occlusion](kind-swift.struct/occlusion.md): A region that covers part of your view.
- [division](kind-swift.struct/division.md): A region that splits your view into separate parts.

## Relationships

### Conforms To

- [Copyable](https://developer.apple.com/documentation/swift/copyable)
- [CustomDebugStringConvertible](https://developer.apple.com/documentation/swift/customdebugstringconvertible)
- [CustomReflectable](https://developer.apple.com/documentation/swift/customreflectable)
- [CustomStringConvertible](https://developer.apple.com/documentation/swift/customstringconvertible)
- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Escapable](https://developer.apple.com/documentation/swift/escapable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Inspecting reserved regions

- [reservedRegions(kind:options:layoutDirectionBehavior:)](../geometryproxy/reservedregions%28kind_options_layoutdirectionbehavior_%29.md): Returns an array of reserved regions that match the selection options you specify.
- [ReservedRegion](../reservedregion.md): A region within a view’s coordinate space that another entity reserves.
- [ReservedRegion.QueryOptions](queryoptions.md): Options for querying reserved regions.
