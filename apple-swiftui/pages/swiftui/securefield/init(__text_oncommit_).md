> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/securefield/init(_:text:oncommit:)

# init(\_:text:onCommit:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

Creates an instance.

> Use [init(\_:text:prompt:)](https://developer.apple.com/documentation/swiftui/securefield/init%28_:text:prompt:%29-40n4d) instead. Add the [onSubmit(of:\_:)](../view/onsubmit%28of___%29.md) view modifier for the `onCommit` behavior.

## Declaration

```swift
nonisolated init(_ titleKey: LocalizedStringKey, text: Binding<String>, onCommit: @escaping () -> Void)
```

## Parameters

- `titleKey`: The key for the localized title of `self`, describing its purpose.
- `text`: The text to display and edit.
- `onCommit`: The action to perform when the user performs an action (usually pressing the Return key) while the secure field has focus.

## See Also

### Creating a secure text field

- [init(\_:text:)](init%28__text_%29.md): Conforms when `Label` is `Text`. Creates a secure field with a prompt generated from a `Text`.
- [init(\_:text:prompt:)](init%28__text_prompt_%29.md): Conforms when `Label` is `Text`. Creates a secure field with a prompt generated from a `Text`.
- [init(text:prompt:label:)](init%28text_prompt_label_%29.md): Conforms when `Label` conforms to `View`. Creates a secure field with a prompt generated from a `Text`.
