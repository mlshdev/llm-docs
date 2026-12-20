> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledocumentanyofrawdatarequest

# MobileDocumentAnyOfRawDataRequest

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

A type that describes a raw data request for any mobile document from a group of requests.

## Declaration

```swift
struct MobileDocumentAnyOfRawDataRequest
```

## Topics

### Initializing a raw data request

- [init()](mobiledocumentanyofrawdatarequest/init%28%29.md): Returns a composite mobile document raw data request.
- [addRequest(\_:)](mobiledocumentanyofrawdatarequest/addrequest%28__%29.md): Adds the request as a candidate of this composite request.

### Handling the response

- [MobileDocumentAnyOfRawDataRequest.Response](mobiledocumentanyofrawdatarequest/response.md): A type that contains the response information from a successful raw data request.

### Default Implementations

- [MobileDocumentRequest Implementations](mobiledocumentanyofrawdatarequest/mobiledocumentrequest-implementations.md)

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [MobileDocumentRequest](mobiledocumentrequest.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Requesting any document type

- [MobileDocumentRequest](mobiledocumentrequest.md): A type that represents a mobile document request.
- [MobileDocumentDisplayRequest](mobiledocumentdisplayrequest.md): A mobile document request that retrieves elements from the holder and displays the results onscreen for visual inspection.
- [MobileDocumentDataRequest](mobiledocumentdatarequest.md): A type that represents a mobile document data request.
- [MobileDocumentRawDataRequest](mobiledocumentrawdatarequest.md): A type that represents a mobile document raw data request.
- [MobileDocumentAnyOfDataRequest](mobiledocumentanyofdatarequest.md): A type that describes a data request for any mobile document from a group of requests.
