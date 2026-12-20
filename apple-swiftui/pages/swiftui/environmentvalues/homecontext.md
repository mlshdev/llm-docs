> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/environmentvalues/homecontext

# homeContext

**Framework:** SwiftUI  
**Kind:** Instance Property  
**Availability:** iOS 27.2+ · iPadOS 27.2+

The context that the Home app provides to your extension’s views.

## Declaration

```swift
var homeContext: HomeContext? { get set }
```

<a id="discussion"></a>

## Discussion

This value is `nil` outside your extension’s content.
