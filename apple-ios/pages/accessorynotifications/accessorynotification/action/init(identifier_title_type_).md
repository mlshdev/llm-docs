> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorynotifications/accessorynotification/action/init(identifier:title:type:)

# init(identifier:title:type:)

**Framework:** Accessory Notifications  
**Kind:** Initializer  
**Availability:** iOS 26.5+

Initializes a notification action with the given identifier, title, and type.

## Declaration

```swift
init(identifier: String, title: String? = nil, type: AccessoryNotification.Action.ActionType)
```

## Parameters

- `identifier`: A unique identifier for the action.
- `title`: The action’s display title.
- `type`: The action’s type.

## See Also

### Creating an action

- [init(identifier:title:type:isDestructive:)](init%28identifier_title_type_isdestructive_%29.md): Initializes a notification action with an identifier, title, type, and destructive state.
