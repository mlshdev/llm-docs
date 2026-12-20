> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/section/init(header:content:)

# init(header:content:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

Creates a section with a header and the provided section content.

> Use [init(content:header:)](https://developer.apple.com/documentation/swiftui/section/init%28content:header:%29-8u854) instead.

## Declaration

```swift
init(header: Parent, @ContentBuilder content: () -> Content)
```

## Parameters

- `header`: A view to use as the section’s header.
- `content`: The section’s content.

## See Also

### Deprecated

- [init(footer:content:)](init%28footer_content_%29.md): Deprecated. Conforms when `Parent` is `EmptyView`, `Content` conforms to `View`, and `Footer` conforms to `View`. Creates a section with a footer and the provided section content.
- [init(header:footer:content:)](init%28header_footer_content_%29.md): Deprecated. Conforms when `Parent` conforms to `View`, `Content` conforms to `View`, and `Footer` conforms to `View`. Creates a section with a header, footer, and the provided section content.
- [collapsible(\_:)](collapsible%28__%29.md): Deprecated. Conforms when `Parent` conforms to `View`, `Content` conforms to `View`, and `Footer` conforms to `View`. Sets whether a section can be collapsed by the user.
