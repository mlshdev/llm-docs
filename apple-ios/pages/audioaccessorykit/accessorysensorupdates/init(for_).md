> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/accessorysensorupdates/init(for:)

# init(for:)

**Framework:** AudioAccessoryKit  
**Kind:** Initializer  
**Availability:** iOS 27.0+

Initializes a sensor update sequence for the specified accessory.

## Declaration

```swift
init(for accessoryIdentifier: String)
```

## Parameters

- `accessoryIdentifier`: The [deviceUID](https://developer.apple.com/documentation/audiotoolbox/auheadtrackingbinauralrenderer/deviceuid) that identifies the accessory from the Audio Unit initialization parameters that the system passes to your audio-rendering extension.

<a id="discussion"></a>

## Discussion

Every iterator that you create from this sequence, or from a copy of it, receives its packets over a shared XPC connection. The system begins acquiring XPC resources after the first iteration begins.
