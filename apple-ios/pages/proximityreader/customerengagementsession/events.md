> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagementsession/events

# events

**Framework:** Proximity Reader  
**Kind:** Instance Property  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

An asynchronous sequence of events that occur during the engagement session.

## Declaration

```swift
final let events: any AsyncSequence<CustomerEngagementSession.Event, Never>
```

## Mentioned In

- [Adding support for Tap to Share to your app](../adding-support-for-tap-to-share-to-your-app.md)

## See Also

### Getting events during a session

- [CustomerEngagementSession.Event](event.md): Events that occur during a customer engagement session.
