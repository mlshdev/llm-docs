> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader

# Proximity Reader (Swift)

**Framework:** Proximity Reader  
**Kind:** Framework  
**Availability:** iOS 15.4+ · iPadOS 15.4+ · Mac Catalyst 15.4+

Accept contactless payments, read identity documents and loyalty passes, and engage customers in store using your iPhone.

## Mentioned In

- [Adding support for Tap to Pay on iPhone to your app](proximityreader/adding-support-for-tap-to-pay-on-iphone-to-your-app.md)
- [Adding support for Tap to Share to your app](proximityreader/adding-support-for-tap-to-share-to-your-app.md)
- [Adopting the Verifier API in your iPhone app](proximityreader/adopting-the-verifier-api-in-your-iphone-app.md)

<a id="Overview"></a>

## Overview

The ProximityReader framework covers contactless payment cards, digital wallet cards and identity passes, and in-store customer engagement. Use it to bring these in-person experiences to your iPhone app without additional hardware, from accepting payments with Tap to Pay on iPhone to exchanging information with a customer’s device with Tap to Share.

Some features require you to coordinate with a participating payment service provider that’s Level 3 certified, and to request an entitlement from Apple. For information on requesting the Tap to Pay on iPhone entitlement, see [Setting up Tap to Pay on iPhone](proximityreader/setting-up-the-entitlement-for-tap-to-pay-on-iphone.md).

> **Note**

> Tap to Pay on iPhone follows the PCI MPoC Standard, which uses Level 2 certified payment kernels and a user interface for reading contactless payment cards. For more information about the security implementation, see [Tap to Pay on iPhone security](https://support.apple.com/guide/security-pdf/sec72cb155f4/web).

## Topics

### Payment cards

Read digital Wallet payments, contactless cards, and Wallet loyalty passes, and keep taking payments when the network is unavailable from your iPhone.

- [Payment cards](proximityreader/payment-cards.md): Accept contactless payments and read loyalty passes with Tap to Pay on iPhone.
- [PaymentCardReader](proximityreader/paymentcardreader.md): An object you use to configure Tap to Pay on iPhone on the current device.
- [PaymentCardReaderSession](proximityreader/paymentcardreadersession.md): The object you use to start reading a contactless payment or loyalty card.

### Mobile documents

Check a person’s information through identity documents stored in Wallet.

- [Mobile documents](proximityreader/mobile-documents.md): Read and verify mobile driver’s licenses and other identity documents with the Verifier API.
- [MobileDocumentReader](proximityreader/mobiledocumentreader.md): An object for configuring mobile document reading on the current device.
- [MobileDocumentReaderSession](proximityreader/mobiledocumentreadersession.md): The object you use to start reading a mobile document.

### Customer engagement

Collect customer information and take payments with Apple Pay.

- [Customer engagement](proximityreader/customer-engagement.md): Exchange information with customers, such as sign-ups, shopping carts, and payments, with Tap to Share.
- [CustomerEngagementSession](proximityreader/customerengagementsession.md): The object you create to discover a customer’s device and send requests to the customer.
- [CustomerEngagement](proximityreader/customerengagement.md): An enumeration of the shared data between the merchant and customer.

### Merchant education

Help merchants get started by showing them how Tap to Pay on iPhone works without leaving your app.

- [Merchant education](proximityreader/merchant-education.md): Show merchants how to accept contactless payments with Tap to Pay on iPhone.
- [ProximityReaderDiscovery](proximityreader/proximityreaderdiscovery.md): An object that presents a UI with information about how to use Tap to Pay on iPhone.

# Proximity Reader (Objective-C)

**Framework:** Proximity Reader  
**Kind:** Framework  
**Availability:** iOS 15.4+ · iPadOS 15.4+ · Mac Catalyst 15.4+

Accept contactless payments, read identity documents and loyalty passes, and engage customers in store using your iPhone.

## Mentioned In

- [Adding support for Tap to Pay on iPhone to your app](proximityreader/adding-support-for-tap-to-pay-on-iphone-to-your-app.md)
- [Adding support for Tap to Share to your app](proximityreader/adding-support-for-tap-to-share-to-your-app.md)
- [Adopting the Verifier API in your iPhone app](proximityreader/adopting-the-verifier-api-in-your-iphone-app.md)

<a id="Overview"></a>

## Overview

The ProximityReader framework covers contactless payment cards, digital wallet cards and identity passes, and in-store customer engagement. Use it to bring these in-person experiences to your iPhone app without additional hardware, from accepting payments with Tap to Pay on iPhone to exchanging information with a customer’s device with Tap to Share.

Some features require you to coordinate with a participating payment service provider that’s Level 3 certified, and to request an entitlement from Apple. For information on requesting the Tap to Pay on iPhone entitlement, see [Setting up Tap to Pay on iPhone](proximityreader/setting-up-the-entitlement-for-tap-to-pay-on-iphone.md).

> **Note**

> Tap to Pay on iPhone follows the PCI MPoC Standard, which uses Level 2 certified payment kernels and a user interface for reading contactless payment cards. For more information about the security implementation, see [Tap to Pay on iPhone security](https://support.apple.com/guide/security-pdf/sec72cb155f4/web).

## Topics

### Payment cards

Read digital Wallet payments, contactless cards, and Wallet loyalty passes, and keep taking payments when the network is unavailable from your iPhone.

- [Payment cards](proximityreader/payment-cards.md): Accept contactless payments and read loyalty passes with Tap to Pay on iPhone.

### Mobile documents

Check a person’s information through identity documents stored in Wallet.

- [Mobile documents](proximityreader/mobile-documents.md): Read and verify mobile driver’s licenses and other identity documents with the Verifier API.

### Customer engagement

Collect customer information and take payments with Apple Pay.

- [Customer engagement](proximityreader/customer-engagement.md): Exchange information with customers, such as sign-ups, shopping carts, and payments, with Tap to Share.

### Merchant education

Help merchants get started by showing them how Tap to Pay on iPhone works without leaving your app.

- [Merchant education](proximityreader/merchant-education.md): Show merchants how to accept contactless payments with Tap to Pay on iPhone.

### Variables

- [ProximityReaderVersionNumber](proximityreader/proximityreaderversionnumber.md): Project version number for ProximityReader.
- [ProximityReaderVersionString](proximityreader/proximityreaderversionstring.md): Project version string for ProximityReader.
