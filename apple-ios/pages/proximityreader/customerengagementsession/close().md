> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagementsession/close()

# close()

**Framework:** Proximity Reader  
**Kind:** Instance Method  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

Closes the engagement session.

## Declaration

```swift
final func close() async throws
```

## Mentioned In

- [Adding support for Tap to Share to your app](../adding-support-for-tap-to-share-to-your-app.md)

<a id="discussion"></a>

## Discussion

When this device disconnects, any paired device that is still connected receives a notification to close its side of the session.

## See Also

### Configuring a session

- [init(configuration:)](init%28configuration_%29.md): Creates a customer engagement session with the specified configuration.
- [CustomerEngagementSession.Configuration](configuration-swift.struct.md): A set of configuration options for a customer engagement session.
- [configuration](configuration-swift.property.md): Configuration for this session.
- [open(using:)](open%28using_%29.md): Opens the engagement session.
- [CustomerEngagement.Token](../customerengagement/token.md): A token that authenticates access to a customer engagement session.
