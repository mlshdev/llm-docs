> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorytransportextension/accessoryworker/authorizationstatus(for:)

# authorizationStatus(for:)

**Framework:** Accessory Transport Extension  
**Kind:** Type Method  
**Availability:** iOS 27.3+

Returns the feature’s current authorization status for an accessory.

## Declaration

```swift
static func authorizationStatus(for accessory: ASAccessory) async throws -> AccessoryFeatureAuthorizationStatus
```

## Parameters

- `accessory`: The accessory to check.

## Mentioned In

- [Sending data to an accessory in the background](../sending-data-to-an-accessory-in-the-background.md)

<a id="discussion"></a>

## Discussion

This method is asynchronous and can throw a generic error. It returns [AccessoryFeatureAuthorizationStatus.unknown](../accessoryfeatureauthorizationstatus/unknown.md) until your app enrolls the feature with [requestAuthorization(for:)](requestauthorization%28for_%29.md), then returns the recorded status on every call after that. Call it before you open a session to confirm the feature is enrolled.

## See Also

### Checking authorization

- [requestAuthorization(for:)](requestauthorization%28for_%29.md): Enrolls the feature for an accessory.
- [AccessoryFeatureAuthorizationStatus](../accessoryfeatureauthorizationstatus.md): A status that describes whether the system authorizes a feature for an accessory.
