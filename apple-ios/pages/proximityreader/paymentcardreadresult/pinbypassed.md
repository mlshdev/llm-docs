> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/paymentcardreadresult/pinbypassed

# pinBypassed

**Framework:** Proximity Reader  
**Kind:** Instance Property  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+

A Boolean value that indicates whether the consumer bypassed the PIN entry.

## Declaration

```swift
let pinBypassed: Bool
```

<a id="discussion"></a>

## Discussion

When the framework sets this property to `false`, the consumer didn’t bypass the PIN entry or it wasn’t required.

## See Also

### Getting the PIN status

- [isPINFallback](ispinfallback.md): A Boolean value that indicates whether the PIN Fallback occurred.
