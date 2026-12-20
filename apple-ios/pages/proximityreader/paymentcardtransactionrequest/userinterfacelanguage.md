> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/paymentcardtransactionrequest/userinterfacelanguage

# userInterfaceLanguage

**Framework:** Proximity Reader  
**Kind:** Instance Property  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+

The language the framework uses when localizing the user interface.

## Declaration

```swift
var userInterfaceLanguage: Locale.Language?
```

<a id="discussion"></a>

## Discussion

Setting this attribute only affects customer facing elements. Screen elements or audio targeted at the merchant (device owner) remain set to the language defined in the system settings. When you set this option to `nil`, the framework uses the person’s preferred language defined in System Settings.
