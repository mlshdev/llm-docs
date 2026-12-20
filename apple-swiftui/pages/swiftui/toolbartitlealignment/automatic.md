> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/toolbartitlealignment/automatic

# automatic

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 27.2+ · iPadOS 27.2+ · Mac Catalyst 27.2+ · macOS 27.2+ · tvOS 27.2+ · visionOS 27.2+ · watchOS 27.2+

The system determines the alignment.

## Declaration

```swift
static let automatic: ToolbarTitleAlignment
```

<a id="discussion"></a>

## Discussion

The system chooses an alignment based on the context the title is rendered in.

When read from [toolbarTitleAlignment](../environmentvalues/toolbartitlealignment.md), this means the system has not resolved an alignment for the title.

## See Also

### Getting title alignment options

- [center](center.md): The title is center-aligned.
- [leading](leading.md): The title is leading-aligned.
