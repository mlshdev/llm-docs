> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/alert/button/cancel(_:action:)

# cancel(\_:action:)

**Framework:** SwiftUI  
**Kind:** Type Method  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

Creates an alert button that indicates cancellation, with a custom label.

> Use View.alert(\_:isPresented:presenting:actions:) instead.

## Declaration

```swift
static func cancel(_ label: Text, action: (() -> Void)? = {}) -> Alert.Button
```

## Parameters

- `label`: The text to display on the button.
- `action`: A closure to execute when the user taps or presses the button.

<a id="return-value"></a>

## Return Value

An alert button that indicates cancellation.

## See Also

### Getting a button

- [default(\_:action:)](default%28__action_%29.md): Deprecated. Creates an alert button with the default style.
- [cancel(\_:)](cancel%28__%29.md): Deprecated. Creates an alert button that indicates cancellation, with a system-provided label.
- [destructive(\_:action:)](destructive%28__action_%29.md): Deprecated. Creates an alert button with a style that indicates a destructive action.
