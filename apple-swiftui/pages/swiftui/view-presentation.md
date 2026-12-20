> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view-presentation

# Presentation modifiers

**Framework:** SwiftUI  
**Kind:** API Collection

Define additional views for the view to present under specified conditions.

<a id="Overview"></a>

## Overview

Use presentation modifiers to show different kinds of modal presentations, like alerts, popovers, sheets, and confirmation dialogs.

Because SwiftUI is a declarative framework, you don’t call a method at the moment you want to present the modal. Rather, you define how the presentation looks and the condition under which SwiftUI should present it. SwiftUI detects when the condition changes and makes the presentation for you. Because you provide a [Binding](binding.md) to the condition that initiates the presentation, SwiftUI can reset the underlying value when the user dismisses the presentation.

For more information about how to use these modifiers, see [Modal presentations](modal-presentations.md).

## Topics

### Alerts

- [alert(\_:isPresented:actions:)](view/alert%28__ispresented_actions_%29.md): Presents an alert when a given condition is true, using a localized string resource for the title.
- [alert(\_:isPresented:presenting:actions:)](view/alert%28__ispresented_presenting_actions_%29.md): Presents an alert using the given data to produce the alert’s content and a localized string resource for a title.
- [alert(\_:item:actions:)](view/alert%28__item_actions_%29.md): Presents an alert using the given data to produce the alert’s content and a text view as a title.
- [alert(error:actions:)](view/alert%28error_actions_%29.md): Presents an alert when an error is present.
- [alert(isPresented:error:actions:)](view/alert%28ispresented_error_actions_%29.md): Presents an alert when an error is present.

### Alerts with a message

- [alert(\_:isPresented:actions:message:)](view/alert%28__ispresented_actions_message_%29.md): Presents an alert with a message when a given condition is true, using a localized string resource for a title.
- [alert(\_:isPresented:presenting:actions:message:)](view/alert%28__ispresented_presenting_actions_message_%29.md): Presents an alert with a message using the given data to produce the alert’s content and a localized string resource for a title.
- [alert(\_:item:actions:message:)](view/alert%28__item_actions_message_%29.md): Presents an alert with a message using the given data to produce the alert’s content and a localized string key for a title.
- [alert(error:actions:message:)](view/alert%28error_actions_message_%29.md): Presents an alert with a message when an error is present.
- [alert(isPresented:error:actions:message:)](view/alert%28ispresented_error_actions_message_%29.md): Presents an alert with a message when an error is present.

### Confirmation dialogs

- [confirmationDialog(\_:isPresented:titleVisibility:actions:)](view/confirmationdialog%28__ispresented_titlevisibility_actions_%29.md): Presents a confirmation dialog when a given condition is true, using a localized string resource for the title.
- [confirmationDialog(\_:isPresented:titleVisibility:presenting:actions:)](view/confirmationdialog%28__ispresented_titlevisibility_presenting_actions_%29.md): Presents a confirmation dialog using data to produce the dialog’s content and a localized string resource for the title.
- [confirmationDialog(\_:item:titleVisibility:actions:)](view/confirmationdialog%28__item_titlevisibility_actions_%29.md): Presents a confirmation dialog using data to produce the dialog’s content and a text view for the title.
- [dismissalConfirmationDialog(\_:shouldPresent:actions:)](view/dismissalconfirmationdialog%28__shouldpresent_actions_%29.md): Presents a confirmation dialog upon an attempt to dismiss the window for this view.

### Confirmation dialogs with a message

- [confirmationDialog(\_:isPresented:titleVisibility:actions:message:)](view/confirmationdialog%28__ispresented_titlevisibility_actions_message_%29.md): Presents a confirmation dialog with a message when a given condition is true, using a localized string resource for the title.
- [confirmationDialog(\_:isPresented:titleVisibility:presenting:actions:message:)](view/confirmationdialog%28__ispresented_titlevisibility_presenting_actions_message_%29.md): Presents a confirmation dialog with a message using data to produce the dialog’s content and a localized string resource for the title.
- [confirmationDialog(\_:item:titleVisibility:actions:message:)](view/confirmationdialog%28__item_titlevisibility_actions_message_%29.md): Presents a confirmation dialog with a message using data to produce the dialog’s content and a text view for the message.
- [dismissalConfirmationDialog(\_:shouldPresent:actions:message:)](view/dismissalconfirmationdialog%28__shouldpresent_actions_message_%29.md): Presents a confirmation dialog upon an attempt to dismiss the window for this view.

### Dialog configuration

- [dialogIcon(\_:)](view/dialogicon%28__%29.md): Configures the icon used by dialogs within this view.
- [dialogSeverity(\_:)](view/dialogseverity%28__%29.md)
- [dialogSuppressionToggle(isSuppressed:)](view/dialogsuppressiontoggle%28issuppressed_%29.md): Enables user suppression of dialogs and alerts presented within `self`, with a default suppression message on macOS. Unused on other platforms.
- [dialogSuppressionToggle(\_:isSuppressed:)](view/dialogsuppressiontoggle%28__issuppressed_%29.md): Enables user suppression of dialogs and alerts presented within `self`, with a custom suppression message on macOS. Unused on other platforms.
- [dialogPreventsAppTermination(\_:)](view/dialogpreventsapptermination%28__%29.md): Whether the alert or confirmation dialog prevents the app from being quit/terminated by the system or app termination menu item.

### Sheets

- [sheet(isPresented:onDismiss:content:)](view/sheet%28ispresented_ondismiss_content_%29.md): Presents a sheet when a binding to a Boolean value that you provide is true.
- [sheet(item:onDismiss:content:)](view/sheet%28item_ondismiss_content_%29.md): Presents a sheet using the given item as a data source for the sheet’s content.
- [fullScreenCover(isPresented:onDismiss:content:)](view/fullscreencover%28ispresented_ondismiss_content_%29.md): Presents a modal view that covers as much of the screen as possible when binding to a Boolean value you provide is true.
- [fullScreenCover(item:onDismiss:content:)](view/fullscreencover%28item_ondismiss_content_%29.md): Presents a modal view that covers as much of the screen as possible using the binding you provide as a data source for the sheet’s content.

### Popovers

- [popover(item:attachmentAnchor:arrowEdge:content:)](view/popover%28item_attachmentanchor_arrowedge_content_%29.md): Presents a popover using the given item as a data source for the popover’s content.
- [popover(isPresented:attachmentAnchor:arrowEdge:content:)](view/popover%28ispresented_attachmentanchor_arrowedge_content_%29.md): Presents a popover when a given condition is true.

### Sheet and popover configuration

- [interactiveDismissDisabled(\_:)](view/interactivedismissdisabled%28__%29.md): Conditionally prevents interactive dismissal of presentations like popovers, sheets, and inspectors.
- [presentationDetents(\_:)](view/presentationdetents%28__%29.md): Sets the available detents for the enclosing sheet.
- [presentationDetents(\_:selection:)](view/presentationdetents%28__selection_%29.md): Sets the available detents for the enclosing sheet, giving you programmatic control of the currently selected detent.
- [presentationDragIndicator(\_:)](view/presentationdragindicator%28__%29.md): Sets the visibility of the drag indicator on top of a sheet.
- [presentationBackground(\_:)](view/presentationbackground%28__%29.md): Sets the presentation background of the enclosing sheet using a shape style.
- [presentationBackground(alignment:content:)](view/presentationbackground%28alignment_content_%29.md): Sets the presentation background of the enclosing sheet to a custom view.
- [presentationBackgroundInteraction(\_:)](view/presentationbackgroundinteraction%28__%29.md): Controls whether people can interact with the view behind a presentation.
- [presentationCompactAdaptation(horizontal:vertical:)](view/presentationcompactadaptation%28horizontal_vertical_%29.md): Specifies how to adapt a presentation to horizontally and vertically compact size classes.
- [presentationCompactAdaptation(\_:)](view/presentationcompactadaptation%28__%29.md): Specifies how to adapt a presentation to compact size classes.
- [presentationContentInteraction(\_:)](view/presentationcontentinteraction%28__%29.md): Configures the behavior of swipe gestures on a presentation.
- [presentationCornerRadius(\_:)](view/presentationcornerradius%28__%29.md): Requests that the presentation have a specific corner radius.
- [presentationSizing(\_:)](view/presentationsizing%28__%29.md): Sets the sizing of the containing presentation.
- [presentationBreakthroughEffect(\_:)](view/presentationbreakthrougheffect%28__%29.md): Changes the way the enclosing presentation breaks through content occluding it.
- [presentationPreventsAppTermination(\_:)](view/presentationpreventsapptermination%28__%29.md): Whether a presentation prevents the app from being terminated/quit by the system or app termination menu item.
- [presentationPlacement(\_:)](view/presentationplacement%28__%29.md): Sets the placement of a presentation within the presenting view.
- [PresentationPlacement](presentationplacement.md): The placement of a presentation within the presenting view.

### File exporter

- [fileExporter(isPresented:document:contentType:defaultFilename:onCompletion:onCancellation:)](view/fileexporter%28ispresented_document_contenttype_defaultfilename_oncompletion_oncancellation_%29.md): Presents a system dialog for allowing the user to export a `WritableDocument` to a file on disk.
- [fileExporter(isPresented:documents:contentTypes:onCompletion:onCancellation:)](view/fileexporter%28ispresented_documents_contenttypes_oncompletion_oncancellation_%29.md): Presents a system dialog for allowing the user to export a collection of objects conforming to `WritableDocument` to files on disk.
- [fileExporter(isPresented:item:contentTypes:defaultFilename:onCompletion:onCancellation:)](view/fileexporter%28ispresented_item_contenttypes_defaultfilename_oncompletion_oncancellation_%29.md): Presents a system dialog allowing the user to export a `Transferable` item to a file on disk.
- [fileExporter(isPresented:items:contentTypes:onCompletion:onCancellation:)](view/fileexporter%28ispresented_items_contenttypes_oncompletion_oncancellation_%29.md): Presents a system dialog allowing the user to export a collection of `Transferable` items to files on disk.
- [fileExporterFilenameLabel(\_:)](view/fileexporterfilenamelabel%28__%29.md): On macOS, configures the `fileExporter` with a label for the file name field.

### File importer

- [fileImporter(isPresented:allowedContentTypes:allowsMultipleSelection:onCompletion:)](view/fileimporter%28ispresented_allowedcontenttypes_allowsmultipleselection_oncompletion_%29.md): Presents a system dialog for allowing the user to import multiple files.
- [fileImporter(isPresented:allowedContentTypes:onCompletion:)](view/fileimporter%28ispresented_allowedcontenttypes_oncompletion_%29.md): Presents a system dialog for allowing the user to import an existing file.
- [fileImporter(isPresented:allowedContentTypes:allowsMultipleSelection:onCompletion:onCancellation:)](view/fileimporter%28ispresented_allowedcontenttypes_allowsmultipleselection_oncompletion_oncancellation_%29.md): Presents a system dialog for allowing the user to import multiple files.

### File mover

- [fileMover(isPresented:file:onCompletion:)](view/filemover%28ispresented_file_oncompletion_%29.md): Presents a system dialog for allowing the user to move an existing file to a new location.
- [fileMover(isPresented:files:onCompletion:)](view/filemover%28ispresented_files_oncompletion_%29.md): Presents a system dialog for allowing the user to move a collection of existing files to a new location.
- [fileMover(isPresented:file:onCompletion:onCancellation:)](view/filemover%28ispresented_file_oncompletion_oncancellation_%29.md): Presents a system dialog for allowing the user to move an existing file to a new location.
- [fileMover(isPresented:files:onCompletion:onCancellation:)](view/filemover%28ispresented_files_oncompletion_oncancellation_%29.md): Presents a system dialog for allowing the user to move a collection of existing files to a new location.

### File dialog configuration

- [fileDialogBrowserOptions(\_:)](view/filedialogbrowseroptions%28__%29.md): On macOS, configures the `fileExporter`, `fileImporter`, or `fileMover` to provide a refined URL search experience: include or exclude hidden files, allow searching by tag, etc.
- [fileDialogConfirmationLabel(\_:)](view/filedialogconfirmationlabel%28__%29.md): On macOS, configures the `fileExporter`, `fileImporter`, or `fileMover` with a custom confirmation button label.
- [fileDialogCustomizationID(\_:)](view/filedialogcustomizationid%28__%29.md): On macOS, configures the `fileExporter`, `fileImporter`, or `fileMover` to persist and restore the file dialog configuration.
- [fileDialogDefaultDirectory(\_:)](view/filedialogdefaultdirectory%28__%29.md): Configures the `fileExporter`, `fileImporter`, or `fileMover` to open with the specified default directory.
- [fileDialogImportsUnresolvedAliases(\_:)](view/filedialogimportsunresolvedaliases%28__%29.md): On macOS, configures the `fileExporter`, `fileImporter`, or `fileMover` behavior when a user chooses an alias.
- [fileDialogMessage(\_:)](view/filedialogmessage%28__%29.md): On macOS, configures the `fileExporter`, `fileImporter`, or `fileMover` with a custom message that is presented to the user, similar to a title.
- [fileDialogURLEnabled(\_:)](view/filedialogurlenabled%28__%29.md): On macOS, configures the `fileImporter` or `fileMover` to conditionally disable presented URLs.

### Foveated streaming

- [foveatedStreamingPauseSheet(session:)](view/foveatedstreamingpausesheet%28session_%29.md): Tells the system to present a sheet with controls for resuming or ending the foveated streaming session when it pauses.

### Screen capture

- [recordingEditor(\_:)](view/recordingeditor%28__%29.md): Presents the recording editor for the given recording URL.
- [recordingEditor(\_:mode:)](view/recordingeditor%28__mode_%29.md): Presents the recording editor for the given recording URL with a specific mode.

### Document browser

- [documentLaunchTitle(\_:)](view/documentlaunchtitle%28__%29.md): Sets the title displayed on the document launch card.
- [documentLaunchSubtitle(\_:)](view/documentlaunchsubtitle%28__%29.md): Sets the subtitle displayed beneath the title on the document launch card.
- [documentBrowserContextMenu(\_:)](view/documentbrowsercontextmenu%28__%29.md): Adds to a `DocumentLaunchView` actions that accept a list of selected files as their parameter.

### Inspectors

- [inspector(isPresented:content:)](view/inspector%28ispresented_content_%29.md): Inserts an inspector at the applied position in the view hierarchy.
- [inspectorColumnWidth(\_:)](view/inspectorcolumnwidth%28__%29.md): Sets a fixed, preferred width for the inspector containing this view when presented as a trailing column.
- [inspectorColumnWidth(min:ideal:max:)](view/inspectorcolumnwidth%28min_ideal_max_%29.md): Sets a flexible, preferred width for the inspector in a trailing-column presentation.

### Quick look previews

- [quickLookPreview(\_:)](view/quicklookpreview%28__%29.md): Presents a Quick Look preview of the contents of a single URL.
- [quickLookPreview(\_:in:)](view/quicklookpreview%28__in_%29.md): Presents a Quick Look preview of the URLs you provide.

### Family Sharing

- [familyActivityPicker(isPresented:selection:)](view/familyactivitypicker%28ispresented_selection_%29.md): Presents an activity picker view as a sheet.
- [familyActivityPicker(headerText:footerText:isPresented:selection:)](view/familyactivitypicker%28headertext_footertext_ispresented_selection_%29.md): Presents an activity picker view as a sheet.
- [familyActivityPicker(title:headerText:footerText:isPresented:selection:)](view/familyactivitypicker%28title_headertext_footertext_ispresented_selection_%29.md): Present an activity picker sheet for selecting apps and websites to manage.

### Live Activities

- [activitySystemActionForegroundColor(\_:)](view/activitysystemactionforegroundcolor%28__%29.md): The text color for the auxiliary action button that the system shows next to a Live Activity on the Lock Screen.
- [activityBackgroundTint(\_:)](view/activitybackgroundtint%28__%29.md): Sets the tint color for the background of a Live Activity that appears on the Lock Screen.

### Game saving

- [gameSaveSyncingAlert(directory:finishedLoading:)](view/gamesavesyncingalert%28directory_finishedloading_%29.md): Presents a modal view while the game synced directory loads.

### Apple Music

- [musicSubscriptionOffer(isPresented:options:onLoadCompletion:)](view/musicsubscriptionoffer%28ispresented_options_onloadcompletion_%29.md): Initiates the process of presenting a sheet with subscription offers for Apple Music when the `isPresented` binding is `true`.

### Contacts

- [contactAccessButtonCaption(\_:)](view/contactaccessbuttoncaption%28__%29.md)
- [contactAccessButtonStyle(\_:)](view/contactaccessbuttonstyle%28__%29.md)
- [contactAccessPicker(isPresented:completionHandler:)](view/contactaccesspicker%28ispresented_completionhandler_%29.md): Modally present UI which allows the user to select which contacts your app has access to.

### StoreKit

- [appStoreOverlay(isPresented:configuration:)](view/appstoreoverlay%28ispresented_configuration_%29.md): Presents a StoreKit overlay when a given condition is true.
- [appStoreMerchandising(isPresented:kind:onDismiss:)](view/appstoremerchandising%28ispresented_kind_ondismiss_%29.md): Display a merchandising view.
- [manageSubscriptionsSheet(isPresented:)](view/managesubscriptionssheet%28ispresented_%29.md): Presents the App Store sheet for managing subscriptions.
- [refundRequestSheet(for:isPresented:onDismiss:)](view/refundrequestsheet%28for_ispresented_ondismiss_%29.md): Display the refund request sheet for the given transaction.
- [offerCodeRedemption(options:isPresented:onCompletion:)](view/offercoderedemption%28options_ispresented_oncompletion_%29.md): Presents a sheet that enables customers to redeem offer codes that you configure in App Store Connect.

### PhotoKit

- [photosPicker(isPresented:selection:matching:preferredItemEncoding:)](view/photospicker%28ispresented_selection_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a `PhotosPickerItem`.
- [photosPicker(isPresented:selection:matching:preferredItemEncoding:photoLibrary:)](view/photospicker%28ispresented_selection_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a `PhotosPickerItem` from a given photo library.
- [photosPicker(isPresented:selection:maxSelectionCount:selectionBehavior:matching:preferredItemEncoding:)](view/photospicker%28ispresented_selection_maxselectioncount_selectionbehavior_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem`.
- [photosPicker(isPresented:selection:maxSelectionCount:selectionBehavior:matching:preferredItemEncoding:photoLibrary:)](view/photospicker%28ispresented_selection_maxselectioncount_selectionbehavior_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem` from a given photo library.
- [photosPicker(isPresented:selection:selectionRange:selectionBehavior:matching:preferredItemEncoding:)](view/photospicker%28ispresented_selection_selectionrange_selectionbehavior_matching_preferreditemencoding_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem`, constrained to a range of selection counts.
- [photosPicker(isPresented:selection:selectionRange:selectionBehavior:matching:preferredItemEncoding:photoLibrary:)](view/photospicker%28ispresented_selection_selectionrange_selectionbehavior_matching_preferreditemencoding_photolibrary_%29.md): Presents a Photos picker that selects a collection of `PhotosPickerItem` from a given photo library, constrained to a range of selection counts.
- [photosPickerAccessoryVisibility(\_:edges:)](view/photospickeraccessoryvisibility%28__edges_%29.md): Sets the accessory visibility of the Photos picker. Accessories include anything between the content and the edge, like the navigation bar or the sidebar.
- [photosPickerAutomaticDismissDisabled(\_:)](view/photospickerautomaticdismissdisabled%28__%29.md): Conditionally prevents automatic dismissal of the Photos picker.
- [photosPickerButtonType(primary:secondary:)](view/photospickerbuttontype%28primary_secondary_%29.md): Sets the primary and secondary button types of the Photos picker.
- [photosPickerContainerIdentifier(\_:)](view/photospickercontaineridentifier%28__%29.md): Limits the Photos picker to only show items in the specified container.
- [photosPickerDisabledCapabilities(\_:)](view/photospickerdisabledcapabilities%28__%29.md): Disables capabilities of the Photos picker.
- [photosPickerMetadataOptions(\_:)](view/photospickermetadataoptions%28__%29.md): Sets metadata options for the Photos picker.
- [photosPickerOnPrimaryAction(\_:)](view/photospickeronprimaryaction%28__%29.md): Sets the primary action handler for the Photos picker.
- [photosPickerOnSecondaryAction(\_:)](view/photospickeronsecondaryaction%28__%29.md): Sets the secondary action handler for the Photos picker.
- [photosPickerPrompt(\_:)](view/photospickerprompt%28__%29.md): Sets the prompt of the Photos picker.
- [photosPickerSearchText(\_:)](view/photospickersearchtext%28__%29.md): Sets search text of the Photos picker.
- [photosPickerStyle(\_:)](view/photospickerstyle%28__%29.md): Sets the mode of the Photos picker.
- [photosPickerTitle(\_:)](view/photospickertitle%28__%29.md): Overrides the title of the Photos picker.
- [photosSharedAlbumCreationSheet(isPresented:defaultTitle:defaultSharingPolicy:photoLibrary:onCompletion:)](view/photossharedalbumcreationsheet%28ispresented_defaulttitle_defaultsharingpolicy_photolibrary_oncompletion_%29.md): Presents a view for allowing the user to create a new shared album.
- [photosSharedAlbumCustomizationSheet(isPresented:albumIdentifier:photoLibrary:onCompletion:)](view/photossharedalbumcustomizationsheet%28ispresented_albumidentifier_photolibrary_oncompletion_%29.md): Presents a view for allowing the user to customize a specified shared album.
- [photosSharedAlbumPostingSheet(isPresented:items:defaultAlbumIdentifier:photoLibrary:completion:)](view/photossharedalbumpostingsheet%28ispresented_items_defaultalbumidentifier_photolibrary_completion_%29.md): Presents an “Add to Shared Album” sheet that allows the user to post the given items to a shared album.
- [photosReferenceImageViewer(asset:onProcessingCompletion:)](view/photosreferenceimageviewer%28asset_onprocessingcompletion_%29.md): Presents an image viewer for an asset in a photo library that contains Apple Reference Image data when `asset` is set.
- [photosReferenceImageViewer(asset:adjustedImage:onProcessingCompletion:)](view/photosreferenceimageviewer%28asset_adjustedimage_onprocessingcompletion_%29.md): Presents an image viewer for an asset in a photo library that contains Apple Reference Image data when `asset` is set.
- [photosReferenceImageViewer(fileURL:onProcessingCompletion:)](view/photosreferenceimageviewer%28fileurl_onprocessingcompletion_%29.md): Presents an image viewer for a given image file containing Apple Reference Image data when `fileURL` is set.
- [photosReferenceImageViewer(fileURL:adjustedImage:onProcessingCompletion:)](view/photosreferenceimageviewer%28fileurl_adjustedimage_onprocessingcompletion_%29.md): Presents an image viewer for a given image file containing Apple Reference Image data when `fileURL` is set.
- [photosReferenceImageViewer(pickerItem:onProcessingCompletion:)](view/photosreferenceimageviewer%28pickeritem_onprocessingcompletion_%29.md): Presents an image viewer for an image containing Apple Reference Image data selected from the Photos picker when `pickerItem` is set.
- [photosReferenceImageViewer(pickerItem:adjustedImage:onProcessingCompletion:)](view/photosreferenceimageviewer%28pickeritem_adjustedimage_onprocessingcompletion_%29.md): Presents an image viewer for an image containing Apple Reference Image data selected from the Photos picker when `pickerItem` is set.
- [photosReferenceImageViewer(pickerResult:onProcessingCompletion:)](view/photosreferenceimageviewer%28pickerresult_onprocessingcompletion_%29.md): Presents an image viewer for the resulting image containing Apple Reference Image data from `PHPickerViewController` when `pickerResult` is set.
- [photosReferenceImageViewer(pickerResult:adjustedImage:onProcessingCompletion:)](view/photosreferenceimageviewer%28pickerresult_adjustedimage_onprocessingcompletion_%29.md): Presents an image viewer for the resulting image containing Apple Reference Image data from `PHPickerViewController` when `pickerResult` is set.

### Translation

- [translationPresentation(isPresented:text:attachmentAnchor:arrowEdge:replacementAction:)](view/translationpresentation%28ispresented_text_attachmentanchor_arrowedge_replacementaction_%29.md): Presents a translation popover when a given condition is true.
- [translationTask(\_:action:)](view/translationtask%28__action_%29.md): Adds a task to perform before this view appears or when the translation configuration changes.
- [translationTask(source:target:action:)](view/translationtask%28source_target_action_%29.md): Adds a task to perform before this view appears or when the specified source or target languages change.
- [translationTask(source:target:preferredStrategy:action:)](view/translationtask%28source_target_preferredstrategy_action_%29.md): Adds a task to perform before this view appears or when the specified source or target languages change.

### Security

- [certificateSheet(trust:title:message:help:)](view/certificatesheet%28trust_title_message_help_%29.md): Displays a certificate sheet using the provided certificate trust.

### Deprecated

- [fileExporter(isPresented:document:contentType:defaultFilename:onCompletion:)](view/fileexporter%28ispresented_document_contenttype_defaultfilename_oncompletion_%29.md): Deprecated. Presents a system dialog for exporting a document that’s stored in a value type, like a structure, to a file on disk.
- [fileExporter(isPresented:documents:contentType:onCompletion:)](view/fileexporter%28ispresented_documents_contenttype_oncompletion_%29.md): Deprecated. Presents a system dialog for exporting a collection of value type documents to files on disk.
- [fileExporter(isPresented:document:contentTypes:defaultFilename:onCompletion:onCancellation:)](view/fileexporter%28ispresented_document_contenttypes_defaultfilename_oncompletion_oncancellation_%29.md): Deprecated. Presents a system dialog for allowing the user to export a `FileDocument` to a file on disk.

## See Also

### Providing interactivity

- [Input and event modifiers](view-input-and-events.md): Supply actions for a view to perform in response to user input and system events.
- [Search modifiers](view-search.md): Enable people to search for content in your app.
- [State modifiers](view-state.md): Access storage and provide child views with configuration data.
