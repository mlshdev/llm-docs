> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorynotifications/alertingcontext/kind-swift.enum/incomingcall

# AlertingContext.Kind.incomingCall

**Framework:** Accessory Notifications  
**Kind:** Case  
**Availability:** iOS 26.5+

An incoming call notification.

## Declaration

```swift
case incomingCall
```

<a id="discussion"></a>

## Discussion

Apply special handling for incoming calls on your accessory, such as full-screen alerts or priority ringtones. The system delivers [AlertingContext.Kind.activeCall](activecall.md) instead if the person answers the call somewhere else, such as on their phone.

## See Also

### Identifying notification types

- [AlertingContext.Kind.notification](notification.md): A standard notification.
- [AlertingContext.Kind.alarm](alarm.md): A classification for alarm notifications.
- [AlertingContext.Kind.timer](timer.md): A timer notification.
- [AlertingContext.Kind.activeCall](activecall.md): An active call notification.
