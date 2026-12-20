> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/picker/init(selection:label:content:)

# init(selection:label:content:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

Creates a picker that displays a custom label.

> Use [init(selection:content:label:)](init%28selection_content_label_%29.md) instead.

## Declaration

```swift
nonisolated init(selection: Binding<SelectionValue>, label: Label, @ContentBuilder content: () -> Content)
```

## Parameters

- `selection`: A binding to a property that determines the currently-selected option.
- `label`: A view that describes the purpose of selecting an option.
- `content`: A view that contains the set of options.

## See Also

### Creating a picker

- [init(\_:selection:content:)](init%28__selection_content_%29.md): Conforms when `Label` is `Text`, `SelectionValue` conforms to `Hashable`, and `Content` conforms to `View`. Creates a picker that generates its label from a localized string resource.
- [init(selection:content:label:)](init%28selection_content_label_%29.md): Conforms when `Label` conforms to `View`, `SelectionValue` conforms to `Hashable`, and `Content` conforms to `View`. Creates a picker that displays a custom label.
