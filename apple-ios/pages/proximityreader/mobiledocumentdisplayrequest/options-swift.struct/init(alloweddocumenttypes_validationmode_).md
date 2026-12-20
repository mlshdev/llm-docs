> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledocumentdisplayrequest/options-swift.struct/init(alloweddocumenttypes:validationmode:)

# init(allowedDocumentTypes:validationMode:)

**Framework:** Proximity Reader  
**Kind:** Initializer  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

Creates a mobile document reader display request options type.

## Declaration

```swift
init(allowedDocumentTypes: [MobileDocumentDisplayRequest.Options.DocumentType] = [], validationMode: MobileDocumentDisplayRequest.Options.ValidationMode = .check)
```

## Parameters

- `allowedDocumentTypes`: The allowed document types of the mobile document request.
- `validationMode`: The validation mode of the mobile document request.
