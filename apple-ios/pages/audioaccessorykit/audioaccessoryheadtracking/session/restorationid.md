> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/session/restorationid

# restorationID

**Framework:** AudioAccessoryKit  
**Kind:** Instance Property  
**Availability:** iOS 27.0+

An identifier that the system uses to wake your extension when sensor data arrives for the accessory.

## Declaration

```swift
final let restorationID: String?
```

<a id="discussion"></a>

## Discussion

When the system wakes your extension from suspension, compare the value of this property to its previous value. An equal value means the new session corresponds to same accessory as before, and that you can resume sending it sensor data.

This property is `nil` when the system can’t provide a restoration ID for the accessory’s underlying connection.

## See Also

### Inspecting the session

- [isHeadTrackingActive](isheadtrackingactive.md): A value that indicates whether head tracking is on for the accessory.
