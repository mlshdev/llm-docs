> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-e12937372d80; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorytransportextension/accessoryfeaturesessionhandler/session

# Session

**Framework:** Accessory Transport Extension  
**Kind:** Associated Type  
**Availability:** iOS 27.3+ beta

A session type that the handler serves.

## Declaration

```swift
associatedtype Session : AccessoryFeatureSession
```

<a id="discussion"></a>

## Discussion

This associated type conforms to [AccessoryFeatureSession](../accessoryfeaturesession.md), and each feature pins it through that feature’s own `Handler` type alias, such as [AccessoryWorker.Handler](../accessoryworker/handler.md).
