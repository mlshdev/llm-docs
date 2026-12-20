> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorynotifications/accessorynotification/action/isdestructive

# isDestructive

**Framework:** Accessory Notifications  
**Kind:** Instance Property  
**Availability:** iOS 27.3+

A Boolean value that indicates whether the action performs a destructive task.

## Declaration

```swift
var isDestructive: Bool { get }
```

<a id="discussion"></a>

## Discussion

Destructive tasks are those that:

- Can’t be undone, such as permanent data deletion
- Require effort to undo, such as archiving a message, or unsubscribing from notifications

Your app can use this property to display a destructive action differently to the person to call extra attention to the action’s consequences. For example, iOS distinguishes a destructive action visually by displaying its title in red.

The app that sends the notification determines whether the action is destructive, and you decide how your accessory displays a destructive action to the person.
