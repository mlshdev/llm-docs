> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/photospicker(ispresented:selection:selectionrange:selectionbehavior:matching:preferreditemencoding:photolibrary:)

# photosPicker(isPresented:selection:selectionRange:selectionBehavior:matching:preferredItemEncoding:photoLibrary:)

**Framework:** PhotosUI  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · visionOS 27.3+

Presents a Photos picker that selects a collection of `PhotosPickerItem` from a given photo library, constrained to a range of selection counts.

## Declaration

```swift
nonisolated func photosPicker<R>(isPresented: Binding<Bool>, selection: Binding<[PhotosPickerItem]>, selectionRange: R, selectionBehavior: PhotosPickerSelectionBehavior = .default, matching filter: PHPickerFilter? = nil, preferredItemEncoding: PhotosPickerItem.EncodingDisambiguationPolicy = .automatic, photoLibrary: PHPhotoLibrary) -> some View where R : RangeExpression, R.Bound == Int

```

## Parameters

- `isPresented`: The binding to whether the Photos picker should be shown.
- `selection`: All items being shown and selected in the Photos picker.
- `selectionRange`: The number of items that can be selected. Leaving a range unbounded applies the default limits.
- `selectionBehavior`: The selection behavior of the Photos picker. Default is `.default`.
- `filter`: Types of items that can be shown. Default is `nil`. Setting it to `nil` means all supported types can be shown.
- `preferredItemEncoding`: The encoding disambiguation policy of selected items. Default is `.automatic`. Setting it to `.automatic` means the best encoding determined by the system will be used.
- `photoLibrary`: The photo library to choose from.

<a id="discussion"></a>

## Discussion

The user explicitly grants access only to items they choose, so photo library access authorization is not needed.

## See Also

### PhotoKit

- [photosPicker(isPresented:selection:matching:preferredItemEncoding:)](photospicker%28ispresented_selection_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a `PhotosPickerItem`.
- [photosPicker(isPresented:selection:matching:preferredItemEncoding:photoLibrary:)](photospicker%28ispresented_selection_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a `PhotosPickerItem` from a given photo library.
- [photosPicker(isPresented:selection:maxSelectionCount:selectionBehavior:matching:preferredItemEncoding:)](photospicker%28ispresented_selection_maxselectioncount_selectionbehavior_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem`.
- [photosPicker(isPresented:selection:maxSelectionCount:selectionBehavior:matching:preferredItemEncoding:photoLibrary:)](photospicker%28ispresented_selection_maxselectioncount_selectionbehavior_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem` from a given photo library.
- [photosPicker(isPresented:selection:selectionRange:selectionBehavior:matching:preferredItemEncoding:)](photospicker%28ispresented_selection_selectionrange_selectionbehavior_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem`, constrained to a range of selection counts.
- [photosPickerAccessoryVisibility(\_:edges:)](photospickeraccessoryvisibility%28__edges_%29.md): Sets the accessory visibility of the Photos picker. Accessories include anything between the content and the edge, like the navigation bar or the sidebar.
- [photosPickerAutomaticDismissDisabled(\_:)](photospickerautomaticdismissdisabled%28__%29.md): Conditionally prevents automatic dismissal of the Photos picker.
- [photosPickerButtonType(primary:secondary:)](photospickerbuttontype%28primary_secondary_%29.md): Sets the primary and secondary button types of the Photos picker.
- [photosPickerContainerIdentifier(\_:)](photospickercontaineridentifier%28__%29.md): Limits the Photos picker to only show items in the specified container.
- [photosPickerDisabledCapabilities(\_:)](photospickerdisabledcapabilities%28__%29.md): Disables capabilities of the Photos picker.
- [photosPickerMetadataOptions(\_:)](photospickermetadataoptions%28__%29.md): Sets metadata options for the Photos picker.
- [photosPickerOnPrimaryAction(\_:)](photospickeronprimaryaction%28__%29.md): Sets the primary action handler for the Photos picker.
- [photosPickerOnSecondaryAction(\_:)](photospickeronsecondaryaction%28__%29.md): Sets the secondary action handler for the Photos picker.
- [photosPickerPrompt(\_:)](photospickerprompt%28__%29.md): Sets the prompt of the Photos picker.
- [photosPickerSearchText(\_:)](photospickersearchtext%28__%29.md): Sets search text of the Photos picker.
