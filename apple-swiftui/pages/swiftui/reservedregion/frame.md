> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/reservedregion/frame

# frame

**Framework:** SwiftUI  
**Kind:** Instance Property  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

The rectangle that describes the region within your view.

## Declaration

```swift
var frame: CGRect { get }
```

<a id="discussion"></a>

## Discussion

The frame uses your view’s own coordinates. It already includes the region’s [margins](margins.md), so you don’t need to add the margins yourself.

## See Also

### Getting the region’s geometry

- [margins](margins.md): The extra space around the reserved area that keeps interactive content clear of it.
