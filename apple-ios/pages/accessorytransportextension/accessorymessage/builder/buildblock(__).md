> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/accessorytransportextension/accessorymessage/builder/buildblock(_:)

# buildBlock(\_:)

**Framework:** Accessory Transport Extension  
**Kind:** Type Method  
**Availability:** iOS 26.5+

Builds an accessory message from one or more payload components.

## Declaration

```swift
static func buildBlock(_ components: AccessoryMessage...) -> AccessoryMessage
```

## Parameters

- `components`: A variadic list of payload objects.
