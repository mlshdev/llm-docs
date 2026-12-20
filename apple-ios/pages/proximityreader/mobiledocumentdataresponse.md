> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledocumentdataresponse

# MobileDocumentDataResponse

**Framework:** Proximity Reader  
**Kind:** Protocol  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

A type that represents a mobile document data response.

## Declaration

```swift
protocol MobileDocumentDataResponse : Hashable, Sendable
```

## Relationships

### Inherits From

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

### Conforming Types

- [MobileDriversLicenseDataRequest.Response](mobiledriverslicensedatarequest/response.md)
- [MobileNationalIDCardDataRequest.Response](mobilenationalidcarddatarequest/response.md)
- [MobilePhotoIDDataRequest.Response](mobilephotoiddatarequest/response.md)

## See Also

### Reading the response

- [MobileDocumentHolderName](mobiledocumentholdername.md): A type that represents the mobile identity document holder’s name.
