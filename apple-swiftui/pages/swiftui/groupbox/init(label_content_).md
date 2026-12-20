> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/groupbox/init(label:content:)

# init(label:content:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 14.0+ (deprecated in 27.3) · iPadOS 14.0+ (deprecated in 27.3) · Mac Catalyst 14.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3)

## Declaration

```swift
nonisolated init(label: Label, @ContentBuilder content: () -> Content)
```

## See Also

### Creating a group box

- [init(content:)](init%28content_%29.md): Conforms when `Label` is `EmptyView` and `Content` conforms to `View`. Creates an unlabeled group box with the provided view content.
- [init(content:label:)](init%28content_label_%29.md): Creates a group box with the provided label and view content.
- [init(\_:content:)](init%28__content_%29.md): Conforms when `Label` is `Text` and `Content` conforms to `View`. Creates a group box with the provided view content and title.
