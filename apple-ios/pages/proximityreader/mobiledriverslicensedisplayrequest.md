> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledriverslicensedisplayrequest

# MobileDriversLicenseDisplayRequest

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+

A mobile driver’s license request that retrieves elements from the holder and displays the results onscreen for visual inspection.

## Declaration

```swift
struct MobileDriversLicenseDisplayRequest
```

## Mentioned In

- [Checking IDs with the Verifier API](checking-ids-with-the-verifier-api.md)

## Topics

### Creating a display request

- [init(elements:options:)](mobiledriverslicensedisplayrequest/init%28elements_options_%29.md): Creates a new mobile driver’s license display request.
- [elements](mobiledriverslicensedisplayrequest/elements.md): The document elements you’re requesting.
- [MobileDriversLicenseDisplayRequest.Element](mobiledriverslicensedisplayrequest/element.md): A type that represents an element you can request from a mobile driver’s license.

### Configuring a display request

- [options](mobiledriverslicensedisplayrequest/options-swift.property.md): An object that customizes how to perform a display request.
- [MobileDriversLicenseDisplayRequest.Options](mobiledriverslicensedisplayrequest/options-swift.struct.md): An object that customizes how to perform a display request.

### Handling the response

- [MobileDriversLicenseDisplayRequest.Response](mobiledriverslicensedisplayrequest/response.md): A type that contains the response information from a successful mobile driver’s license display request.

### Default Implementations

- [MobileDocumentRequest Implementations](mobiledriverslicensedisplayrequest/mobiledocumentrequest-implementations.md)

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [MobileDocumentRequest](mobiledocumentrequest.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Requesting a driver’s license

- [MobileDriversLicenseDataRequest](mobiledriverslicensedatarequest.md): A mobile driver’s license request that retrieves elements from the holder and returns the validated document elements.
- [MobileDriversLicenseRawDataRequest](mobiledriverslicenserawdatarequest.md): A mobile driver’s license request which retrieves elements from the holder and returns the raw response data for processing.
