> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/photospickeraspectratio(_:)

# photosPickerAspectRatio(\_:)

**Framework:** PhotosUI  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+

Sets the aspect ratio of items in the Photos picker.

## Declaration

```swift
nonisolated func photosPickerAspectRatio(_ aspectRatio: PHPickerAspectRatio?) -> some View

```

## Parameters

- `aspectRatio`: The aspect ratio of items in the picker. `nil` uses the default aspect ratio.

<a id="return-value"></a>

## Return Value

A Photos picker with the specified aspect ratio.
