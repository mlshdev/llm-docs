> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/paymentcardreader/updateevent/progress(_:)

# PaymentCardReader.UpdateEvent.progress(\_:)

**Framework:** Proximity Reader  
**Kind:** Case  
**Availability:** iOS 15.4+ (deprecated in 16.0) · iPadOS 15.4+ (deprecated in 16.0) · Mac Catalyst 17.0+ (deprecated in 17.0)

The current update progress, specified as an integer value from 1 to 100.

> Use PaymentCardReader.Event

## Declaration

```swift
case progress(Int)
```

<a id="discussion"></a>

## Discussion

This value represents the completion percentage of the update process.
