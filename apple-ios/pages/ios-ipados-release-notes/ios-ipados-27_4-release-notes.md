> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27_4-release-notes

# iOS & iPadOS 27.4 Beta Release Notes

**Kind:** Article

Update your apps to use new features, and test your apps against API changes.

<a id="Overview"></a>

## Overview

The iOS & iPadOS 27.4 SDK provides support to develop apps for iPhone and iPad running iOS & iPadOS 27.4 beta. The SDK comes bundled with Xcode 27.4. For information on the compatibility requirements for Xcode 27.4, see [Xcode 27.4 Release Notes](https://developer.apple.com/documentation/Xcode-Release-Notes/xcode-27_4-release-notes).

<a id="Trust-Evaluation"></a>

### Trust Evaluation

<a id="Deprecations"></a>

#### Deprecations

- Certificate trust evaluation no longer fetches a missing intermediate certificate from the Authority Information Access (AIA) `caIssuers` URL during TLS handshakes and Basic X.509 policy evaluation. If a connection fails to build a trust chain after this change, confirm the server sends its complete intermediate certificate chain during the handshake. Servers and services that relied on clients fetching an intermediate from the AIA extension must serve necessary CA certificates directly instead. Root certificates can continue to be omitted. (192098607)

## See Also

### iOS & iPadOS 27

- [iOS & iPadOS 27.3 Release Notes](ios-ipados-27_3-release-notes.md): Update your apps to use new features, and test your apps against API changes.
- [iOS & iPadOS 27.2 Release Notes](ios-ipados-27_2-release-notes.md): Update your apps to use new features, and test your apps against API changes.
- [iOS & iPadOS 27 Release Notes](ios-ipados-27-release-notes.md): Update your apps to use new features, and test your apps against API changes.
