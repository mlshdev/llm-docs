> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/photosreferenceimageviewer(pickeritem:adjustedimage:onprocessingcompletion:)

# photosReferenceImageViewer(pickerItem:adjustedImage:onProcessingCompletion:)

**Framework:** PhotosUI  
**Kind:** Instance Method  
**Availability:** iOS 27.2+ · iPadOS 27.2+ · Mac Catalyst 27.2+ · macOS 27.2+

Presents an image viewer for an image containing Apple Reference Image data selected from the Photos picker when `pickerItem` is set.

## Declaration

```swift
@MainActor @preconcurrency func photosReferenceImageViewer(pickerItem: Binding<PhotosPickerItem?>, adjustedImage: CGImage?, onProcessingCompletion: ((Result<PHAsset, any Error>) -> Void)?) -> some View

```

<a id="discussion"></a>

## Discussion

- Parameters

  - pickerItem: The `PhotosPickerItem` returned from a SwiftUI Photos picker.
  - adjustedImage: An adjusted rendition of the picked image to display in place of it. Pass `nil` to show the picked image itself. If the image can’t be read, the viewer shows the unadjusted picked image instead, without reporting an error. Don’t modify the image’s underlying pixel data while it’s displayed. The reference image is still read from the picked image, not from this image.
  - onProcessingCompletion: An optional closure called when processing completes. The closure contains a result with either the newly created asset that contains the processed reference image, or an error detailing why the processing failed. The original asset is deleted, so you should use the returned asset as the new representation of the originally provided picker item.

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
- [photosPickerButtonType(primary:secondary:)](photospickerbuttontype%28primary_secondary_%29.md): Sets the primary and secondary button types of the Photos picker.
- [photosPickerContainerIdentifier(\_:)](photospickercontaineridentifier%28__%29.md): Limits the Photos picker to only show items in the specified container.
- [photosPickerDisabledCapabilities(\_:)](photospickerdisabledcapabilities%28__%29.md): Disables capabilities of the Photos picker.
- [photosPickerMetadataOptions(\_:)](photospickermetadataoptions%28__%29.md): Sets metadata options for the Photos picker.
- [photosPickerOnPrimaryAction(\_:)](photospickeronprimaryaction%28__%29.md): Sets the primary action handler for the Photos picker.
- [photosPickerOnSecondaryAction(\_:)](photospickeronsecondaryaction%28__%29.md): Sets the secondary action handler for the Photos picker.
- [photosPickerPrompt(\_:)](photospickerprompt%28__%29.md): Sets the prompt of the Photos picker.
