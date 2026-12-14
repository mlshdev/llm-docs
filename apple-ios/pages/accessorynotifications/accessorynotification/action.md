> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorynotifications/accessorynotification/action

# AccessoryNotification.Action

**Framework:** Accessory Notifications  
**Kind:** Structure  
**Availability:** iOS 26.5+

A possible user interaction with a notification.

## Declaration

```swift
struct Action
```

## Topics

### Creating an action

- [init(identifier:title:type:)](action/init%28identifier_title_type_%29.md): Initializes a notification action with the given identifier, title, and type.
- [init(identifier:title:type:isDestructive:)](action/init%28identifier_title_type_isdestructive_%29.md): Initializes a notification action with an identifier, title, type, and destructive state.

### Identifying an action

- [identifier](action/identifier.md): A unique identifier for the action.
- [title](action/title.md): A title for the action.

### Determining the action type

- [type](action/type.md): A type for the action.
- [AccessoryNotification.Action.ActionType](action/actiontype.md): The types of actions available for a notification.

### Distinguishing destructive actions

- [isDestructive](action/isdestructive.md): A Boolean value that indicates whether the action performs a destructive task.

## Relationships

### Conforms To

- [Decodable](https://developer.apple.com/documentation/swift/decodable)
- [Encodable](https://developer.apple.com/documentation/swift/encodable)
- [Equatable](https://developer.apple.com/documentation/swift/equatable)

## See Also

### Handling user interactions

- [actions](actions.md): An array of possible interactions that a person can have with the notification.
