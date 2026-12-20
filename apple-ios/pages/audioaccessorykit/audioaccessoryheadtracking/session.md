> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/session

# AudioAccessoryHeadTracking.Session

**Framework:** AudioAccessoryKit  
**Kind:** Class  
**Availability:** iOS 27.0+

An object that forwards head-tracking sensor data from the accessory to the system’s Spatial Audio renderer.

## Declaration

```swift
final class Session
```

<a id="overview"></a>

## Overview

The system provides your handler with this session by invoking [activate(for:)](handler/activate%28for_%29.md) when a head-tracking session starts, and invalidates the session by invoking [invalidate()](handler/invalidate%28%29.md) when the session ends.

Forward head-tracking sensor data from your accessory through this session by calling [sendDataToAudioExtension(\_:)](session/senddatatoaudioextension%28__%29.md).

## Topics

### Inspecting the session

- [restorationID](session/restorationid.md): An identifier that the system uses to wake your extension when sensor data arrives for the accessory.
- [isHeadTrackingActive](session/isheadtrackingactive.md): A value that indicates whether head tracking is on for the accessory.

### Forwarding sensor data

- [sendDataToAudioExtension(\_:)](session/senddatatoaudioextension%28__%29.md): Forwards head-tracking sensor data from the accessory to the system’s Spatial Audio renderer.

## Relationships

### Conforms To

- [AccessoryFeatureSession](../../accessorytransportextension/accessoryfeaturesession.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)
