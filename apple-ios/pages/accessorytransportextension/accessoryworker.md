> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorytransportextension/accessoryworker

# AccessoryWorker

**Framework:** Accessory Transport Extension  
**Kind:** Structure  
**Availability:** iOS 27.3+

A feature that carries data between your data provider and transport extensions.

## Declaration

```swift
struct AccessoryWorker
```

## Mentioned In

- [Sending data to an accessory in the background](sending-data-to-an-accessory-in-the-background.md)

<a id="overview"></a>

## Overview

An *accessory worker* exchanges information with your accessory in the background, without waiting for a person to open your app. Create an instance of this structure in the `extensionPoint` of your [AccessoryDataProvider](accessorydataprovider.md) extension, and open sessions from your transport extension with [makeFeatureSession(\_:)](accessorytransportsession/makefeaturesession%28__%29.md) in response to events from your accessory. Your app defines the data format, and the Accessory Transport Extension framework treats the data as opaque, with no additional encryption. Enroll the feature for each accessory with [requestAuthorization(for:)](accessoryworker/requestauthorization%28for_%29.md). For more information, see [Sending data to an accessory in the background](sending-data-to-an-accessory-in-the-background.md).

> **Important**

> Don’t use `AccessoryWorker` for tasks unrelated to servicing your app’s connected accessory.

<a id="Run-tasks-within-system-constraints"></a>

## Run tasks within system constraints

Each accessory worker task is one feature session. Your app’s extension can run as many tasks as it needs because the system doesn’t throttle accessory worker tasks, cap their number, or limit how long each task runs. Stop each task as soon as its work finishes to protect the device’s resources and battery life.

The system applies memory and thermal constraints to accessory worker tasks, and can pause or stop a task when the device is under pressure. Build your extension to tolerate interruptions.

> **Note**

> Use [AccessoryGPUWorker](accessorygpuworker.md) for intensive tasks. The system applies separate limits to GPU worker tasks. When another app shares your accessory, the system applies that app’s limits independently of yours.

## Topics

### Handling data-provider sessions

- [AccessoryWorker.Handler](accessoryworker/handler.md): A handler type for the session’s data provider.
- [AccessoryWorker.Session](accessoryworker/session.md): A class that represents the data provider within a session.

### Handling transport-extension sessions

- [AccessoryWorker.FeatureSession](accessoryworker/featuresession.md): A class that represents the session’s transport extension.

### Checking authorization

- [authorizationStatus(for:)](accessoryworker/authorizationstatus%28for_%29.md): Returns the feature’s current authorization status for an accessory.
- [requestAuthorization(for:)](accessoryworker/requestauthorization%28for_%29.md): Enrolls the feature for an accessory.
- [AccessoryFeatureAuthorizationStatus](accessoryfeatureauthorizationstatus.md): A status that describes whether the system authorizes a feature for an accessory.

### Creating the feature

- [init(\_:)](accessoryworker/init%28__%29.md): Initializes a worker feature with a handler factory.

## Relationships

### Conforms To

- [AccessoryFeature](accessoryfeature.md)
- [AppExtensionPoint.Capability](https://developer.apple.com/documentation/extensionfoundation/appextensionpoint/capability)
- [Identifiable](https://developer.apple.com/documentation/swift/identifiable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Background work

- [Sending data to an accessory in the background](sending-data-to-an-accessory-in-the-background.md): Move data between your accessory and your app when a person’s device is asleep or your app is in the background.
- [AccessoryGPUWorker](accessorygpuworker.md): A feature for GPU work that carries data between your data provider and transport extensions.
