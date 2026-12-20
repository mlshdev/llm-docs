> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/accessorysensorupdates/streamerror

# AccessorySensorUpdates.StreamError

**Framework:** AudioAccessoryKit  
**Kind:** Enumeration  
**Availability:** iOS 27.0+

An error that a sensor update sequence throws when it can’t continue delivering data.

## Declaration

```swift
enum StreamError
```

## Topics

### Error cases

- [AccessorySensorUpdates.StreamError.connectionLost](streamerror/connectionlost.md): A value that indicates that the stream ends because the XPC connection fails.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Error](https://developer.apple.com/documentation/swift/error)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [LocalizedError](https://developer.apple.com/documentation/foundation/localizederror)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)
