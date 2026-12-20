> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledriverslicensedatarequest

# MobileDriversLicenseDataRequest

**Framework:** Proximity Reader  
**Kind:** Structure  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+

A mobile driver’s license request that retrieves elements from the holder and returns the validated document elements.

## Declaration

```swift
struct MobileDriversLicenseDataRequest
```

## Mentioned In

- [Checking IDs with the Verifier API](checking-ids-with-the-verifier-api.md)

## Topics

### Creating a data request

- [init(retainedElements:nonRetainedElements:)](mobiledriverslicensedatarequest/init%28retainedelements_nonretainedelements_%29.md): Returns a mobile driver’s license data request.
- [retainedElements](mobiledriverslicensedatarequest/retainedelements.md): The document elements you’re requesting and intend to retain for an indefinite period of time.
- [nonRetainedElements](mobiledriverslicensedatarequest/nonretainedelements.md): The document elements you’re requesting and intend to retain no longer than necessary to process the result in realtime.
- [MobileDriversLicenseDataRequest.Element](mobiledriverslicensedatarequest/element.md): A type that represents an element you can request from a mobile driver’s license.

### Handling the Response

- [MobileDriversLicenseDataRequest.Response](mobiledriverslicensedatarequest/response.md): A type that contains the response information from a successful mobile driver’s license data request.

### Default Implementations

- [MobileDocumentRequest Implementations](mobiledriverslicensedatarequest/mobiledocumentrequest-implementations.md)

## Relationships

### Conforms To

- [Copyable](https://developer.apple.com/documentation/swift/copyable)
- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Escapable](https://developer.apple.com/documentation/swift/escapable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [MobileDocumentDataRequest](mobiledocumentdatarequest.md)
- [MobileDocumentRequest](mobiledocumentrequest.md)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Requesting a driver’s license

- [MobileDriversLicenseDisplayRequest](mobiledriverslicensedisplayrequest.md): A mobile driver’s license request that retrieves elements from the holder and displays the results onscreen for visual inspection.
- [MobileDriversLicenseRawDataRequest](mobiledriverslicenserawdatarequest.md): A mobile driver’s license request which retrieves elements from the holder and returns the raw response data for processing.
