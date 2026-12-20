> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobiledriverslicensedatarequest/response/documentelements-swift.struct/dhscompliancestatus

# MobileDriversLicenseDataRequest.Response.DocumentElements.DHSComplianceStatus

**Framework:** Proximity Reader  
**Kind:** Enumeration  
**Availability:** iOS 17.2+ · iPadOS 17.2+ · Mac Catalyst 17.2+

A type that represents the mobile driver’s license’ DHS (U.S. Department of Homeland Security) compliance status.

## Declaration

```swift
enum DHSComplianceStatus
```

<a id="overview"></a>

## Overview

This is also known as the document’s “REAL ID status”.

## Topics

### Enumeration Cases

- [MobileDriversLicenseDataRequest.Response.DocumentElements.DHSComplianceStatus.compliant](dhscompliancestatus/compliant.md): A constant that indicates the mobile driver’s license is DHS compliant.
- [MobileDriversLicenseDataRequest.Response.DocumentElements.DHSComplianceStatus.noncompliant](dhscompliancestatus/noncompliant.md): A constant that indicates the mobile driver’s license is not DHS compliant.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)
