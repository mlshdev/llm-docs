> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobilenationalidcarddatarequest/nonretainedelements

# nonRetainedElements

**Framework:** Proximity Reader  
**Kind:** Instance Property  
**Availability:** iOS 18.0+ · iPadOS 18.0+ · Mac Catalyst 18.0+

The document elements you’re requesting and intend to retain no longer than necessary to process the result in realtime.

## Declaration

```swift
var nonRetainedElements: [MobileNationalIDCardDataRequest.Element]
```

## See Also

### Configuring the request details

- [region](region.md): The region of the document you’re requesting.
- [retainedElements](retainedelements.md): The document elements you’re requesting and intend to retain for an indefinite period of time.
- [MobileNationalIDCardDataRequest.Element](element.md): A type that represents an element you can request from a mobile national ID card.
