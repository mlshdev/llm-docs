> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/session/isheadtrackingactive

# isHeadTrackingActive

**Framework:** AudioAccessoryKit  
**Kind:** Instance Property  
**Availability:** iOS 27.0+

A value that indicates whether head tracking is on for the accessory.

## Declaration

```swift
final var isHeadTrackingActive: Bool { get }
```

<a id="discussion"></a>

## Discussion

Read this property at the start of a session to set up the extension’s initial state. After that, check [headTrackingStateDidChange(isActive:)](../handler/headtrackingstatedidchange%28isactive_%29.md) for head-tracking status updates.

## See Also

### Inspecting the session

- [restorationID](restorationid.md): An identifier that the system uses to wake your extension when sensor data arrives for the accessory.
