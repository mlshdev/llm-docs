> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/handler/headtrackingstatedidchange(isactive:)

# headTrackingStateDidChange(isActive:)

**Framework:** AudioAccessoryKit  
**Kind:** Instance Method  
**Availability:** iOS 27.0+

Notifies the handler when someone adjusts the system Head Tracking setting for the accessory.

## Declaration

```swift
func headTrackingStateDidChange(isActive: Bool)
```

## Parameters

- `isActive`: A value that indicates whether the system Head Tracking setting is on.

<a id="discussion"></a>

## Discussion

A person adjusts the system Head Tracking setting in Settings or Control Center.

When `true`, sample the accessory’s head-tracking sensor and forward the samples through [sendDataToAudioExtension(\_:)](../session/senddatatoaudioextension%28__%29.md). When `false`, stop sampling.
