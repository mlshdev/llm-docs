> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobilephotoiddatarequest

# MobilePhotoIDDataRequest

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

A photo ID request that retrieves elements from the holder and returns the validated document elements.

## Declaration

```swift
struct MobilePhotoIDDataRequest
```

## Topics

### Creating a data request

- [init(retainedElements:nonRetainedElements:)](mobilephotoiddatarequest/init%28retainedelements_nonretainedelements_%29.md): Returns a photo ID data request.
- [MobilePhotoIDDataRequest.Element](mobilephotoiddatarequest/element.md): A type that represents an element you can request from a photo ID.
- [nonRetainedElements](mobilephotoiddatarequest/nonretainedelements.md): The document elements you’re requesting and intend to retain no longer than necessary to process the result in realtime.
- [retainedElements](mobilephotoiddatarequest/retainedelements.md): The document elements you’re requesting and intend to retain for an indefinite period of time.

### Handling the response

- [MobilePhotoIDDataRequest.Response](mobilephotoiddatarequest/response.md): A type that contains the response information from a successful photo ID data request.

### Default Implementations

- [MobileDocumentRequest Implementations](mobilephotoiddatarequest/mobiledocumentrequest-implementations.md)

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [MobileDocumentDataRequest](mobiledocumentdatarequest.md)
- [MobileDocumentRequest](mobiledocumentrequest.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Requesting a photo ID

- [MobilePhotoIDRawDataRequest](mobilephotoidrawdatarequest.md): A photo ID request which retrieves elements from the holder and returns the raw response data for processing.
