> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/session/senddatatoaudioextension(_:)

# sendDataToAudioExtension(\_:)

**Framework:** AudioAccessoryKit  
**Kind:** Instance Method  
**Availability:** iOS 27.0+

Forwards head-tracking sensor data from the accessory to the system’s Spatial Audio renderer.

## Declaration

```swift
final func sendDataToAudioExtension(_ data: Data) throws
```

## Parameters

- `data`: The raw sensor frame. This method throws [AudioAccessoryError.invalidDataSize](../../audioaccessoryerror/invaliddatasize.md) if the frame isn’t between 1 and 70 bytes, inclusive.

<a id="discussion"></a>

## Discussion

This method throws [AudioAccessoryError.notActivated](../../audioaccessoryerror/notactivated.md) if the session doesn’t have an active XPC connection to the system, such as before the system calls [activate(for:)](../handler/activate%28for_%29.md) or after it calls [invalidate()](../handler/invalidate%28%29.md).

Define the byte format yourself and decode data that your rendering extension receives through [AccessorySensorUpdates](../../accessorysensorupdates.md) using the same format.
