> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledocumentrequest/photoiddata(retaining:notretaining:)

# photoIDData(retaining:notRetaining:)

**Framework:** Proximity Reader  
**Kind:** Type Method  
**Availability:** iOS 26.0+ · iPadOS 26.0+ · Mac Catalyst 26.0+

A request which retrieves elements from the holder and returns the validated document elements.

## Declaration

```swift
static func photoIDData(retaining retainedElements: [MobilePhotoIDDataRequest.Element], notRetaining nonRetainedElements: [MobilePhotoIDDataRequest.Element]) -> Self
```
