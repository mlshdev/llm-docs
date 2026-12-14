> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/handler/activate(for:)

# activate(for:)

**Framework:** AudioAccessoryKit  
**Kind:** Instance Method  
**Availability:** iOS 27.0+

Notifies the handler that a head-tracking session starts.

## Declaration

```swift
func activate(for session: AudioAccessoryHeadTracking.Session)
```

## Parameters

- `session`: A reference to the session through which your handler forwards sensor data to the system’s Spatial Audio renderer.

<a id="discussion"></a>

## Discussion

Read the session’s [restorationID](../session/restorationid.md) property in this method if your extension needs to resume accessory sensor delivery after the system wakes from a previous suspension.

## See Also

### Handling the session life cycle

- [invalidate()](invalidate%28%29.md): Notifies the handler when the head-tracking session ends.
