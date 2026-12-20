> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorynotifications/alertingcontext/kind-swift.enum/activecall

# AlertingContext.Kind.activeCall

**Framework:** Accessory Notifications  
**Kind:** Case  
**Availability:** iOS 27.3+

An active call notification.

## Declaration

```swift
case activeCall
```

<a id="discussion"></a>

## Discussion

This case indicates a call is in progress, unlike [AlertingContext.Kind.incomingCall](incomingcall.md), which indicates a call is still attempting to connect by ringing, for example.

A notification’s alerting context is this case if the person answers on their phone, for example, instead of your accessory.

## See Also

### Identifying notification types

- [AlertingContext.Kind.notification](notification.md): A standard notification.
- [AlertingContext.Kind.incomingCall](incomingcall.md): An incoming call notification.
- [AlertingContext.Kind.alarm](alarm.md): A classification for alarm notifications.
- [AlertingContext.Kind.timer](timer.md): A timer notification.
