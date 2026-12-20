> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobilephotoidrawdatarequest

# MobilePhotoIDRawDataRequest

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

A photo ID request which retrieves elements from the holder and returns the raw response data for processing.

## Declaration

```swift
struct MobilePhotoIDRawDataRequest
```

## Topics

### Creating a raw data request

- [init(retainedElements:nonRetainedElements:)](mobilephotoidrawdatarequest/init%28retainedelements_nonretainedelements_%29.md): Returns a photo ID raw data request.
- [MobilePhotoIDRawDataRequest.Element](mobilephotoidrawdatarequest/element.md): A type representing an element that you can request from a photo ID.
- [nonRetainedElements](mobilephotoidrawdatarequest/nonretainedelements.md): The document elements you’re requesting and intend to retain no longer than is necessary to process the result in realtime.
- [retainedElements](mobilephotoidrawdatarequest/retainedelements.md): The document elements you’re requesting and intend to retain for an indefinite period of time.

### Handling the response

- [MobilePhotoIDRawDataRequest.Response](mobilephotoidrawdatarequest/response.md): A type that contains the response information from a successful photo ID raw data request.

### Initializers

- [init(retainedElements:nonRetainedElements:issuerIdentifiers:)](mobilephotoidrawdatarequest/init%28retainedelements_nonretainedelements_issueridentifiers_%29.md): Returns a photo ID raw data request with issuer identifiers.

### Instance Properties

- [issuerIdentifiers](mobilephotoidrawdatarequest/issueridentifiers.md): The subject key identifiers of the issuers trusted by the reader.

### Default Implementations

- [MobileDocumentRequest Implementations](mobilephotoidrawdatarequest/mobiledocumentrequest-implementations.md)

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [MobileDocumentRawDataRequest](mobiledocumentrawdatarequest.md)
- [MobileDocumentRequest](mobiledocumentrequest.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Requesting a photo ID

- [MobilePhotoIDDataRequest](mobilephotoiddatarequest.md): A photo ID request that retrieves elements from the holder and returns the validated document elements.
