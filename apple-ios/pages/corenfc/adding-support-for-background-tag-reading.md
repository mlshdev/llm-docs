> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/corenfc/adding-support-for-background-tag-reading

# Adding Support for Background Tag Reading (Swift)

**Framework:** Core NFC  
**Kind:** Article

Allow users to scan NFC tags without an app using background tag reading.

<a id="overview"></a>

## Overview

On iPhones that support background tag reading, the system scans for and reads NFC data without requiring users to scan tags using an app. The system displays a pop-up notification each time it reads a new tag. After the user taps the notification, the system delivers the tag data to the appropriate app. If the iPhone is locked, the system prompts the user to unlock the phone before providing the tag data to the app.

> **Note**

>  iPhone XS and later support background tag reading.

To avoid unintentional tag reading, the system reads tags in the background only when the user’s iPhone is in use. Also, be aware there are times when the display is on and background tag reading is unavailable, such as if:

- The device has never been unlocked.
- A Core NFC reader session is in progress.
- Apple Pay Wallet is in use.
- The camera is in use.
- Airplane mode is enabled.

<a id="Process-Scanned-Tags"></a>

### Process Scanned Tags

After the device scans an NFC tag while in background tag reading mode, the system inspects the tag’s NDEF message for a URI record by looking for an [NFCNDEFPayload](nfcndefpayload.md) object with the following property values:

- [typeNameFormat](nfcndefpayload/typenameformat.md) equal to [NFCTypeNameFormat.nfcWellKnown](nfctypenameformat/nfcwellknown.md)
- [type](nfcndefpayload/type.md) equal to “U”

If the NDEF message contains more than one URI record, the system uses the first one. The URI record must contain either a universal link or a supported URL scheme.

<a id="Use-Universal-Links"></a>

#### Use Universal Links

For universal links, the system launches (or brings to the foreground) the app associated with the universal link after the user taps the notification. The system sends the NDEF message to the app as an [NSUserActivity](https://developer.apple.com/documentation/foundation/nsuseractivity) object. If there are no installed apps associated with the universal link, the system opens the link in Safari.

<a id="Use-URL-Schemes"></a>

#### Use URL Schemes

The system processes NDEF payloads containing a URI for a URL scheme in the same way as universal links. The system displays a notification after reading the tag. When the user taps the notification, the system launches the app that supports the URL scheme.

Background tag reading supports the following URL schemes:

| URL Scheme | Example |
| --- | --- |
| Website URL (HTTP/HTTPS) | https://www.example.com |
| Email | mailto:user@example.com |
| SMS | sms:+14085551212 |
| Telephone | tel:+14085551212 |
| FaceTime | facetime://user@example.com |
| FaceTime Audio | facetime-audio://user@example.com |
| Maps | http://maps.apple.com/?address=Apple%20Park,Cupertino,California |
| HomeKit Accessory Setup | X-HM://12345 |

For more information on URL schemes, see [Apple URL Scheme Reference](https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007899).

> **Note**

>  Background tag reading doesn’t support custom URL schemes. Use universal links instead.

<a id="Configure-Your-App"></a>

### Configure Your App

Add support for background tag reading to your app by turning on *Associated Domains* under the project’s Capabilities tab. This step adds the [Associated Domains Entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.associated-domains) to your project’s entitlement file and to the app ID. Next, enter the domain for each universal link supported by your app.

![A screenshot of Xcode highlighting the Associated Domain capabilities setting.](https://developer.apple.com/images/com.apple.corenfc/media-3225639@2x.png)

<a id="Handle-Tag-Delivery"></a>

### Handle Tag Delivery

To handle the NDEF message read from the tag, implement the [scene(\_:continue:)](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene%28_:continue:%29) method in your scene delegate. The system calls this method to deliver the tag data to your app in an [NSUserActivity](https://developer.apple.com/documentation/foundation/nsuseractivity) object. The user activity has an [activityType](https://developer.apple.com/documentation/foundation/nsuseractivity/activitytype) of [NSUserActivityTypeBrowsingWeb](https://developer.apple.com/documentation/foundation/nsuseractivitytypebrowsingweb), and the tag data is available in the [ndefMessagePayload](https://developer.apple.com/documentation/foundation/nsuseractivity/ndefmessagepayload) property.

If tapping the notification launches your app, the system delivers the user activity in the scene’s connection options instead. In your scene delegate’s [scene(\_:willConnectTo:options:)](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene%28_:willconnectto:options:%29) method, pass each activity in [userActivities](https://developer.apple.com/documentation/uikit/uiscene/connectionoptions/useractivities) to the same code.

For user activities not generated by background tag reading, [ndefMessagePayload](https://developer.apple.com/documentation/foundation/nsuseractivity/ndefmessagepayload) returns a message that contains only one [NFCNDEFPayload](nfcndefpayload.md) record. That record has a [typeNameFormat](nfcndefpayload/typenameformat.md) of [NFCTypeNameFormat.empty](nfctypenameformat/empty.md).

Listing 1. Process data from a tag read in the background

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    for userActivity in connectionOptions.userActivities {
        self.scene(scene, continue: userActivity)
    }
}

func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb else {
        return
    }

    // Confirm that the NSUserActivity object contains a valid NDEF message.
    let ndefMessage = userActivity.ndefMessagePayload
    guard !ndefMessage.records.isEmpty,
        ndefMessage.records[0].typeNameFormat != .empty else {
            return
    }

    // Send the message to `MessagesTableViewController` for processing.
    guard let navigationController = window?.rootViewController as? UINavigationController else {
        return
    }

    navigationController.popToRootViewController(animated: true)
    let messageTableViewController = navigationController.topViewController as? MessagesTableViewController
    messageTableViewController?.addMessage(fromUserActivity: ndefMessage)
}

```

Not all devices support background tag reading, so be sure to provide the user the option to read tags directly from your app. For more information, see [Building an NFC Tag-Reader App](building-an-nfc-tag-reader-app.md).

## See Also

### Essentials

- [Building an NFC Tag-Reader App](building-an-nfc-tag-reader-app.md): Read NFC tags with NDEF messages in your app.
- [NFCReaderUsageDescription](https://developer.apple.com/documentation/bundleresources/information-property-list/nfcreaderusagedescription): A message that tells people why the app is requesting access to the device’s NFC hardware.

# Adding Support for Background Tag Reading (Objective-C)

**Framework:** Core NFC  
**Kind:** Article

Allow users to scan NFC tags without an app using background tag reading.

<a id="overview"></a>

## Overview

On iPhones that support background tag reading, the system scans for and reads NFC data without requiring users to scan tags using an app. The system displays a pop-up notification each time it reads a new tag. After the user taps the notification, the system delivers the tag data to the appropriate app. If the iPhone is locked, the system prompts the user to unlock the phone before providing the tag data to the app.

> **Note**

>  iPhone XS and later support background tag reading.

To avoid unintentional tag reading, the system reads tags in the background only when the user’s iPhone is in use. Also, be aware there are times when the display is on and background tag reading is unavailable, such as if:

- The device has never been unlocked.
- A Core NFC reader session is in progress.
- Apple Pay Wallet is in use.
- The camera is in use.
- Airplane mode is enabled.

<a id="Process-Scanned-Tags"></a>

### Process Scanned Tags

After the device scans an NFC tag while in background tag reading mode, the system inspects the tag’s NDEF message for a URI record by looking for an [NFCNDEFPayload](nfcndefpayload.md) object with the following property values:

- [typeNameFormat](nfcndefpayload/typenameformat.md) equal to [NFCTypeNameFormatNFCWellKnown](nfctypenameformat/nfcwellknown.md)
- [type](nfcndefpayload/type.md) equal to “U”

If the NDEF message contains more than one URI record, the system uses the first one. The URI record must contain either a universal link or a supported URL scheme.

<a id="Use-Universal-Links"></a>

#### Use Universal Links

For universal links, the system launches (or brings to the foreground) the app associated with the universal link after the user taps the notification. The system sends the NDEF message to the app as an [NSUserActivity](https://developer.apple.com/documentation/foundation/nsuseractivity) object. If there are no installed apps associated with the universal link, the system opens the link in Safari.

<a id="Use-URL-Schemes"></a>

#### Use URL Schemes

The system processes NDEF payloads containing a URI for a URL scheme in the same way as universal links. The system displays a notification after reading the tag. When the user taps the notification, the system launches the app that supports the URL scheme.

Background tag reading supports the following URL schemes:

| URL Scheme | Example |
| --- | --- |
| Website URL (HTTP/HTTPS) | https://www.example.com |
| Email | mailto:user@example.com |
| SMS | sms:+14085551212 |
| Telephone | tel:+14085551212 |
| FaceTime | facetime://user@example.com |
| FaceTime Audio | facetime-audio://user@example.com |
| Maps | http://maps.apple.com/?address=Apple%20Park,Cupertino,California |
| HomeKit Accessory Setup | X-HM://12345 |

For more information on URL schemes, see [Apple URL Scheme Reference](https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007899).

> **Note**

>  Background tag reading doesn’t support custom URL schemes. Use universal links instead.

<a id="Configure-Your-App"></a>

### Configure Your App

Add support for background tag reading to your app by turning on *Associated Domains* under the project’s Capabilities tab. This step adds the [Associated Domains Entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.associated-domains) to your project’s entitlement file and to the app ID. Next, enter the domain for each universal link supported by your app.

![A screenshot of Xcode highlighting the Associated Domain capabilities setting.](https://developer.apple.com/images/com.apple.corenfc/media-3225639@2x.png)

<a id="Handle-Tag-Delivery"></a>

### Handle Tag Delivery

To handle the NDEF message read from the tag, implement the [scene:continueUserActivity:](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene%28_:continue:%29) method in your scene delegate. The system calls this method to deliver the tag data to your app in an [NSUserActivity](https://developer.apple.com/documentation/foundation/nsuseractivity) object. The user activity has an [activityType](https://developer.apple.com/documentation/foundation/nsuseractivity/activitytype) of [NSUserActivityTypeBrowsingWeb](https://developer.apple.com/documentation/foundation/nsuseractivitytypebrowsingweb), and the tag data is available in the [ndefMessagePayload](https://developer.apple.com/documentation/foundation/nsuseractivity/ndefmessagepayload) property.

If tapping the notification launches your app, the system delivers the user activity in the scene’s connection options instead. In your scene delegate’s [scene:willConnectToSession:options:](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene%28_:willconnectto:options:%29) method, pass each activity in [userActivities](https://developer.apple.com/documentation/uikit/uiscene/connectionoptions/useractivities) to the same code.

For user activities not generated by background tag reading, [ndefMessagePayload](https://developer.apple.com/documentation/foundation/nsuseractivity/ndefmessagepayload) returns a message that contains only one [NFCNDEFPayload](nfcndefpayload.md) record. That record has a [typeNameFormat](nfcndefpayload/typenameformat.md) of [NFCTypeNameFormatEmpty](nfctypenameformat/empty.md).

Listing 1. Process data from a tag read in the background

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    for userActivity in connectionOptions.userActivities {
        self.scene(scene, continue: userActivity)
    }
}

func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb else {
        return
    }

    // Confirm that the NSUserActivity object contains a valid NDEF message.
    let ndefMessage = userActivity.ndefMessagePayload
    guard !ndefMessage.records.isEmpty,
        ndefMessage.records[0].typeNameFormat != .empty else {
            return
    }

    // Send the message to `MessagesTableViewController` for processing.
    guard let navigationController = window?.rootViewController as? UINavigationController else {
        return
    }

    navigationController.popToRootViewController(animated: true)
    let messageTableViewController = navigationController.topViewController as? MessagesTableViewController
    messageTableViewController?.addMessage(fromUserActivity: ndefMessage)
}

```

Not all devices support background tag reading, so be sure to provide the user the option to read tags directly from your app. For more information, see [Building an NFC Tag-Reader App](building-an-nfc-tag-reader-app.md).

## See Also

### Essentials

- [Building an NFC Tag-Reader App](building-an-nfc-tag-reader-app.md): Read NFC tags with NDEF messages in your app.
- [NFCReaderUsageDescription](https://developer.apple.com/documentation/bundleresources/information-property-list/nfcreaderusagedescription): A message that tells people why the app is requesting access to the device’s NFC hardware.
