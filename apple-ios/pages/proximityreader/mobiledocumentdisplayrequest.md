> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledocumentdisplayrequest

# MobileDocumentDisplayRequest

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

A mobile document request that retrieves elements from the holder and displays the results onscreen for visual inspection.

## Declaration

```swift
struct MobileDocumentDisplayRequest
```

## Topics

### Creating a display request

- [init(elements:options:)](mobiledocumentdisplayrequest/init%28elements_options_%29.md): Creates a new mobile document display request.
- [MobileDocumentDisplayRequest.Element](mobiledocumentdisplayrequest/element.md): A type that represents an element you can request from a mobile document.

### Configuring a display request

- [MobileDocumentDisplayRequest.Options](mobiledocumentdisplayrequest/options-swift.struct.md): An object that customizes how to perform a display request.
- [options](mobiledocumentdisplayrequest/options-swift.property.md): An object that customizes how to perform a display request.

### Handling the response

- [MobileDocumentDisplayRequest.Response](mobiledocumentdisplayrequest/response.md): A type that contains the response information from a successful mobile document display request.

### Instance Properties

- [elements](mobiledocumentdisplayrequest/elements.md): The document elements you’re requesting.

### Default Implementations

- [MobileDocumentRequest Implementations](mobiledocumentdisplayrequest/mobiledocumentrequest-implementations.md)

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
- [MobileDocumentDataRequest](mobiledocumentdatarequest.md): A type that represents a mobile document data request.
- [MobileDocumentRawDataRequest](mobiledocumentrawdatarequest.md): A type that represents a mobile document raw data request.
- [MobileDocumentAnyOfDataRequest](mobiledocumentanyofdatarequest.md): A type that describes a data request for any mobile document from a group of requests.
- [MobileDocumentAnyOfRawDataRequest](mobiledocumentanyofrawdatarequest.md): A type that describes a raw data request for any mobile document from a group of requests.
