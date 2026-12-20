> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/wifiaware/wapublisherlistener/action/addingconnections(from:)

# addingConnections(from:)

**Framework:** Wi-Fi Aware  
**Kind:** Type Method  
**Availability:** iOS 26.4+ · iPadOS 26.4+ · Mac Catalyst 26.4+

Makes additional network connections over a preexisting Wi-Fi Aware data path without publishing or advertising services over Wi-Fi Aware.

## Declaration

```swift
static func addingConnections(from pairedDevices: WAPublisherListener.Devices) -> WAPublisherListener.Action
```

## Parameters

- `pairedDevices`: The remote devices from which to accept connections. The `NetworkListener` isn’t activated if the system doesn’t specify any devices.

<a id="return-value"></a>

## Return Value

A new [WAPublisherListener.Action](../action.md) that configures the listener to accept network connections from specified paired devices.

<a id="Discussion"></a>

## Discussion

Set up your app’s first connection to a device using Wi-Fi Aware service discovery. Apps can do so by defining a single “control” service used for initial discovery and connection, and creating a [NetworkListener](https://developer.apple.com/documentation/network/networklistener) for that service via [connecting(to:from:datapath:)](connecting%28to_from_datapath_%29.md). Subsequent connections may then use a `.addingConnections` [NetworkListener](https://developer.apple.com/documentation/network/networklistener) to quickly connect without going through the service discovery process again.

The framework limits the listener to accepting connections from the paired devices specified.

> **Important**

> Your app must have at least one pre-existing [NetworkConnection](https://developer.apple.com/documentation/network/networkconnection) to a remote device before it can make additional connections to an `.addingConnections NetworkListener` on that device.

```swift
// Create a listener to add new connections.
let listener = try NetworkListener(for:
            .wifiAware(.addingConnections(from: .matching(devices))),
        using: .parameters({
             TCP()
}))

// Get the port number once the listener is in the ready state.
guard let port = listener.port { return }

// Send the port number to the client device or devices over the control connection.
```
