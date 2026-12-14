> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryerror

# AudioAccessoryError

**Framework:** AudioAccessoryKit  
**Kind:** Enumeration  
**Availability:** iOS 27.0+

An error that occurs when the system can’t forward a frame of head-tracking sensor data to the Spatial Audio renderer.

## Declaration

```swift
enum AudioAccessoryError
```

<a id="overview"></a>

## Overview

Use these cases to identify why a call to [sendDataToAudioExtension(\_:)](audioaccessoryheadtracking/session/senddatatoaudioextension%28__%29.md) fails.

## Topics

### Error cases

- [AudioAccessoryError.invalidDataSize](audioaccessoryerror/invaliddatasize.md): A value that indicates the sensor frame is empty or larger than 70 bytes.
- [AudioAccessoryError.notActivated](audioaccessoryerror/notactivated.md): A value that indicates the session doesn’t have an active writer to forward sensor data to the system.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Error](https://developer.apple.com/documentation/swift/error)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [LocalizedError](https://developer.apple.com/documentation/foundation/localizederror)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Errors

- [AccessoryControlDevice.Error](accessorycontroldevice/error.md): An error that occurs during audio accessory configuration operations.
