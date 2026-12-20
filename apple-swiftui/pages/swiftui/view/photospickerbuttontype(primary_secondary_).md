> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/photospickerbuttontype(primary:secondary:)

# photosPickerButtonType(primary:secondary:)

**Framework:** PhotosUI  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+

Sets the primary and secondary button types of the Photos picker.

## Declaration

```swift
nonisolated func photosPickerButtonType(primary: PHPickerPrimaryButtonType, secondary: PHPickerSecondaryButtonType) -> some View

```

## Parameters

- `primary`: The primary button type of the Photos picker.
- `secondary`: The secondary button type of the Photos picker.

<a id="return-value"></a>

## Return Value

A Photos picker with specified primary and secondary button types.

## See Also

### PhotoKit

- [photosPicker(isPresented:selection:matching:preferredItemEncoding:)](photospicker%28ispresented_selection_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a `PhotosPickerItem`.
- [photosPicker(isPresented:selection:matching:preferredItemEncoding:photoLibrary:)](photospicker%28ispresented_selection_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a `PhotosPickerItem` from a given photo library.
- [photosPicker(isPresented:selection:maxSelectionCount:selectionBehavior:matching:preferredItemEncoding:)](photospicker%28ispresented_selection_maxselectioncount_selectionbehavior_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem`.
- [photosPicker(isPresented:selection:maxSelectionCount:selectionBehavior:matching:preferredItemEncoding:photoLibrary:)](photospicker%28ispresented_selection_maxselectioncount_selectionbehavior_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem` from a given photo library.
- [photosPicker(isPresented:selection:selectionRange:selectionBehavior:matching:preferredItemEncoding:)](photospicker%28ispresented_selection_selectionrange_selectionbehavior_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem`, constrained to a range of selection counts.
- [photosPicker(isPresented:selection:selectionRange:selectionBehavior:matching:preferredItemEncoding:photoLibrary:)](photospicker%28ispresented_selection_selectionrange_selectionbehavior_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem` from a given photo library, constrained to a range of selection counts.
- [photosPickerAccessoryVisibility(\_:edges:)](photospickeraccessoryvisibility%28__edges_%29.md): Sets the accessory visibility of the Photos picker. Accessories include anything between the content and the edge, like the navigation bar or the sidebar.
- [photosPickerAutomaticDismissDisabled(\_:)](photospickerautomaticdismissdisabled%28__%29.md): Conditionally prevents automatic dismissal of the Photos picker.
- [photosPickerContainerIdentifier(\_:)](photospickercontaineridentifier%28__%29.md): Limits the Photos picker to only show items in the specified container.
- [photosPickerDisabledCapabilities(\_:)](photospickerdisabledcapabilities%28__%29.md): Disables capabilities of the Photos picker.
- [photosPickerMetadataOptions(\_:)](photospickermetadataoptions%28__%29.md): Sets metadata options for the Photos picker.
- [photosPickerOnPrimaryAction(\_:)](photospickeronprimaryaction%28__%29.md): Sets the primary action handler for the Photos picker.
- [photosPickerOnSecondaryAction(\_:)](photospickeronsecondaryaction%28__%29.md): Sets the secondary action handler for the Photos picker.
- [photosPickerPrompt(\_:)](photospickerprompt%28__%29.md): Sets the prompt of the Photos picker.
- [photosPickerSearchText(\_:)](photospickersearchtext%28__%29.md): Sets search text of the Photos picker.
