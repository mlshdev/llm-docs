> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorytransportextension/accessoryworker/requestauthorization(for:)

# requestAuthorization(for:)

**Framework:** Accessory Transport Extension  
**Kind:** Type Method  
**Availability:** iOS 27.3+

Enrolls the feature for an accessory.

## Declaration

```swift
static func requestAuthorization(for accessory: ASAccessory) async throws -> AccessoryFeatureAuthorizationStatus
```

## Parameters

- `accessory`: The accessory for which to enroll the feature.

## Mentioned In

- [Sending data to an accessory in the background](../sending-data-to-an-accessory-in-the-background.md)

<a id="discussion"></a>

## Discussion

Enrollment doesn’t prompt the person, and it lasts until the person unpairs the accessory or removes your app.

When multiple apps work with the same accessory, each app needs to enroll the feature independently.

If you call this method again after the first enrollment, it returns the recorded status.

This method throws [AccessoryTransportSession.Error.unavailable](../accessorytransportsession/error/unavailable.md) when the device isn’t eligible for the feature. It also throws a generic error when the system can’t record the enrollment, for example, when the accessory hasn’t finished setup or isn’t paired with your app.

## See Also

### Checking authorization

- [authorizationStatus(for:)](authorizationstatus%28for_%29.md): Returns the feature’s current authorization status for an accessory.
- [AccessoryFeatureAuthorizationStatus](../accessoryfeatureauthorizationstatus.md): A status that describes whether the system authorizes a feature for an accessory.
