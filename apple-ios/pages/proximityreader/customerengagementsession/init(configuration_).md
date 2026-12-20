> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/customerengagementsession/init(configuration:)

# init(configuration:)

**Framework:** Proximity Reader  
**Kind:** Initializer  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+

Creates a customer engagement session with the specified configuration.

## Declaration

```swift
init(configuration: CustomerEngagementSession.Configuration)
```

## See Also

### Configuring a session

- [CustomerEngagementSession.Configuration](configuration-swift.struct.md): A set of configuration options for a customer engagement session.
- [configuration](configuration-swift.property.md): Configuration for this session.
- [open(using:)](open%28using_%29.md): Opens the engagement session.
- [close()](close%28%29.md): Closes the engagement session.
- [CustomerEngagement.Token](../customerengagement/token.md): A token that authenticates access to a customer engagement session.
