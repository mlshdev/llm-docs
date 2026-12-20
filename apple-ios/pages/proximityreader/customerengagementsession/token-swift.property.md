> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagementsession/token-swift.property

# token

**Framework:** Proximity Reader  
**Kind:** Instance Property  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

The session token.

## Declaration

```swift
final let token: CustomerEngagementSession.Token
```

<a id="discussion"></a>

## Discussion

This token can be associated with the customer profile and used to check if the new session is a reconnection of the previous session.

## See Also

### Associating a customer and resuming a session

- [CustomerEngagementSession.Token](token-swift.struct.md): A session token.
