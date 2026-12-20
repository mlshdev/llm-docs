> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/modifiedcontent/accessibility(identifier:)

# accessibility(identifier:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3) · watchOS 6.0+ (deprecated in 27.3)

Uses the specified string to identify the view.

> Use [accessibilityIdentifier(\_:)](accessibilityidentifier%28__%29.md) instead.

## Declaration

```swift
nonisolated func accessibility(identifier: String) -> ModifiedContent<Content, Modifier>
```

<a id="discussion"></a>

## Discussion

Use this value for testing. It isn’t visible to the user.

## See Also

### Deprecated methods

- [accessibility(activationPoint:)](accessibility%28activationpoint_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Specifies the point where activations occur in the view.
- [accessibility(addTraits:)](accessibility%28addtraits_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Adds the given traits to the view.
- [accessibility(hidden:)](accessibility%28hidden_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Specifies whether to hide this view from system accessibility features.
- [accessibility(hint:)](accessibility%28hint_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Communicates to the user what happens after performing the view’s action.
- [accessibility(inputLabels:)](accessibility%28inputlabels_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Sets alternate input labels with which users identify a view.
- [accessibility(label:)](accessibility%28label_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Adds a label to the view that describes its contents.
- [accessibility(removeTraits:)](accessibility%28removetraits_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Removes the given traits from this view.
- [accessibility(selectionIdentifier:)](accessibility%28selectionidentifier_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Sets a selection identifier for this view’s accessibility element.
- [accessibility(sortPriority:)](accessibility%28sortpriority_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Sets the sort priority order for this view’s accessibility element, relative to other elements at the same level.
- [accessibility(value:)](accessibility%28value_%29.md): Deprecated. Conforms when `Modifier` is `AccessibilityAttachmentModifier`. Adds a textual description of the value that the view contains.
