> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorynotifications/accessorynotification/action/init(identifier:title:type:isdestructive:)

# init(identifier:title:type:isDestructive:)

**Framework:** Accessory Notifications  
**Kind:** Initializer  
**Availability:** iOS 27.3+

Initializes a notification action with an identifier, title, type, and destructive state.

## Declaration

```swift
init(identifier: String, title: String? = nil, type: AccessoryNotification.Action.ActionType, isDestructive: Bool)
```

## Parameters

- `identifier`: A unique identifier for the action.
- `title`: The action’s display title.
- `type`: The action’s type.
- `isDestructive`: A Boolean value that indicates whether the action performs a destructive task.

## See Also

### Creating an action

- [init(identifier:title:type:)](init%28identifier_title_type_%29.md): Initializes a notification action with the given identifier, title, and type.
