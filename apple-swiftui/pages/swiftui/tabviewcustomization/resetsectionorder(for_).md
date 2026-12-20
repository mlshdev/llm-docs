> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/tabviewcustomization/resetsectionorder(for:)

# resetSectionOrder(for:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 18.0+ (deprecated in 27.3) · iPadOS 18.0+ (deprecated in 27.3) · Mac Catalyst 18.0+ (deprecated in 27.3) · macOS 15.0+ (deprecated in 27.3) · visionOS 2.0+ (deprecated in 27.3)

Resets ordering back to the default for the section with `sectionID`, preserving any customized tab visibilities.

> Use the \`section\` subscript and call \`resetTabOrder\` instead.

## Declaration

```swift
mutating func resetSectionOrder(for sectionID: String)
```
