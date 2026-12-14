> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorytransportextension/accessoryfeatureruntimesession/activate()

# activate()

**Framework:** Accessory Transport Extension  
**Kind:** Instance Method  
**Availability:** iOS 27.3+

Registers the session and requests that the system start it.

## Declaration

```swift
func activate() async throws
```

## Mentioned In

- [Sending data to an accessory in the background](../sending-data-to-an-accessory-in-the-background.md)

<a id="discussion"></a>

## Discussion

The system calls [sessionStarted(\_:)](../accessoryfeatureruntimesessionhandler/sessionstarted%28__%29.md) only when the session starts, which happens after the system registers the session and your app enrolls the feature. The system doesn’t notify your extension when it defers a session. For more information about feature enrollment, see [Accessory features](../accessory-features.md).

This method throws [AccessoryTransportSession.Error.unavailable](../accessorytransportsession/error/unavailable.md) if the feature isn’t available on the device, and it throws an error if your app already has a live session for the same feature.

This method doesn’t throw when the feature isn’t enrolled for the accessory. Check the status with [authorizationStatus(for:)](../accessoryworker/authorizationstatus%28for_%29.md) before you call this method.

## Default Implementations

### AccessoryFeatureRuntimeSession Implementations

- [activate()](activate%28%29-6fbg3.md)

## See Also

### Managing the session life cycle

- [invalidate()](invalidate%28%29.md): Unregisters the session.
