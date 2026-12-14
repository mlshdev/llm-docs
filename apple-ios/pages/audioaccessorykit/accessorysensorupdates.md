> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/accessorysensorupdates

# AccessorySensorUpdates

**Framework:** AudioAccessoryKit  
**Kind:** Structure  
**Availability:** iOS 27.0+

An asynchronous sequence of raw head-tracking sensor frames from a connected audio accessory.

## Declaration

```swift
struct AccessorySensorUpdates
```

<a id="overview"></a>

## Overview

This structure conforms to `AsyncSequence`. Iterate it within your audio-rendering extension to receive head-tracking sensor data for your accessory. To set up the audio-rendering extension, see [Rendering Spatial Audio from Bluetooth headphones](https://developer.apple.com/documentation/audiotoolbox/rendering-spatial-audio-from-bluetooth-headphones).

Your app implements a data-provider extension ([AccessoryDataProvider](../accessorytransportextension/accessorydataprovider.md)) that forwards head-tracking sensor data through [AudioAccessoryHeadTracking](audioaccessoryheadtracking.md).

Create this sequence by passing the renderer’s `deviceUID` value to [init(for:)](accessorysensorupdates/init%28for_%29.md).

This sequence yields an element for each frame, which is the unaltered payload your data-provider extension sends; for more information, see [sendDataToAudioExtension(\_:)](audioaccessoryheadtracking/session/senddatatoaudioextension%28__%29.md). Decode each frame using the byte format your data-provider extension defines.

## Topics

### Creating a sequence

- [init(for:)](accessorysensorupdates/init%28for_%29.md): Initializes a sensor update sequence for the specified accessory.

### Checking availability

- [isSupported](accessorysensorupdates/issupported.md): A Boolean value that indicates whether the system supports head-tracking sensor data updates.

### Handling stream errors

- [AccessorySensorUpdates.StreamError](accessorysensorupdates/streamerror.md): An error that a sensor update sequence throws when it can’t continue delivering data.

## Relationships

### Conforms To

- [AsyncSequence](https://developer.apple.com/documentation/swift/asyncsequence)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Spatial Audio

- [AudioAccessoryHeadTracking](audioaccessoryheadtracking.md): A class that forwards head-tracking sensor data from your audio accessory to the system’s Spatial Audio renderer.
