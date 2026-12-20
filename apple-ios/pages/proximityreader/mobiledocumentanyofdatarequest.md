> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledocumentanyofdatarequest

# MobileDocumentAnyOfDataRequest

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

A type that describes a data request for any mobile document from a group of requests.

## Declaration

```swift
struct MobileDocumentAnyOfDataRequest
```

## Topics

### Initializing a request

- [init()](mobiledocumentanyofdatarequest/init%28%29.md): Returns a composite mobile document data request.

### Handling the response

- [MobileDocumentAnyOfDataRequest.Response](mobiledocumentanyofdatarequest/response.md): A type that contains the response information from a successful data request.

### Instance Methods

- [addRequest(\_:)](mobiledocumentanyofdatarequest/addrequest%28__%29.md): Adds the request as a candidate of this composite request.

### Default Implementations

- [MobileDocumentRequest Implementations](mobiledocumentanyofdatarequest/mobiledocumentrequest-implementations.md)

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
- [MobileDocumentAnyOfRawDataRequest](mobiledocumentanyofrawdatarequest.md): A type that describes a raw data request for any mobile document from a group of requests.
