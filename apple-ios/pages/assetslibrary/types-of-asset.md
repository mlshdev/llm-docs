> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/types-of-asset

# Types of asset (Swift)

**Framework:** Assets Library  
**Kind:** API Collection

Constants to identify types of asset.

## See Also

### Constants

- [Notification keys](notification-keys.md): Keys used to get values from the user information dictionary of the [ALAssetsLibraryChangedNotification](alassetslibrarychangednotification.md) notification.
- [Error domain](error-domain.md): Constant for the AssetsLibrary domain.
- [Error codes](error-codes.md): AssetsLibrary-related error codes

# Types of asset (Objective-C)

**Framework:** Assets Library  
**Kind:** API Collection

Constants to identify types of asset.

## Topics

### Constants

- [ALAssetsGroupLibrary](alassetsgrouplibrary.md): Deprecated. The Library group that includes all assets that are synced from iTunes.
- [ALAssetsGroupAlbum](alassetsgroupalbum.md): Deprecated. All the albums created on the device or synced from iTunes, not including Photo Stream or Shared Streams
- [ALAssetsGroupEvent](alassetsgroupevent.md): Deprecated. All events, including those created during Camera Connection Kit import.
- [ALAssetsGroupFaces](alassetsgroupfaces.md): Deprecated. All the faces albums synced from iTunes.
- [ALAssetsGroupSavedPhotos](alassetsgroupsavedphotos.md): Deprecated. All the photos in the Camera Roll.
- [ALAssetsGroupPhotoStream](alassetsgroupphotostream.md): Deprecated. The PhotoStream album.
- [ALAssetsGroupAll](alassetsgroupall.md): Deprecated. The same as ORing together all the group types except for [ALAssetsGroupLibrary](alassetsgrouplibrary.md).

## See Also

### Constants

- [ALAssetsGroupType](alassetsgrouptype.md): Deprecated. A bitfield to identify types of asset.
- [ALAssetOrientation](alassetorientation.md): Deprecated. Constants to indicate the orientation of an asset.
- [ALAssetsLibraryGroupsEnumerationResultsBlock](alassetslibrarygroupsenumerationresultsblock.md): Deprecated. Signature for the block executed when a match is found during enumeration using [enumerateGroupsWithTypes:usingBlock:failureBlock:](alassetslibrary/enumerategroupswithtypes_usingblock_failureblock_.md).
- [ALAssetsLibraryAssetForURLResultBlock](alassetslibraryassetforurlresultblock.md): Deprecated. Signature for the block executed if the user has granted access to the caller to access the data managed by the framework in [assetForURL:resultBlock:failureBlock:](alassetslibrary/assetforurl_resultblock_failureblock_.md).
- [ALAssetsLibraryWriteImageCompletionBlock](alassetslibrarywriteimagecompletionblock.md): Deprecated. Signature for the block executed when [writeImageToSavedPhotosAlbum:orientation:completionBlock:](alassetslibrary/writeimagetosavedphotosalbum_orientation_completionblock_.md) completes.
- [ALAssetsLibraryWriteVideoCompletionBlock](alassetslibrarywritevideocompletionblock.md): Deprecated. Signature for the block executed when [writeVideoAtPathToSavedPhotosAlbum:completionBlock:](alassetslibrary/writevideoatpathtosavedphotosalbum_completionblock_.md) completes.
- [ALAssetsLibraryAccessFailureBlock](alassetslibraryaccessfailureblock.md): Deprecated. Signature for the block executed if the user does not grant access to the caller to access the data managed by the framework.
- [ALAssetsLibraryGroupResultBlock](alassetslibrarygroupresultblock.md): Deprecated. Signature for the block executed if the user grants access to the caller to access the data managed by the framework..
- [ALAuthorizationStatus](alauthorizationstatus.md): Deprecated. Constants to indicate authorization status.
- [Notification keys](notification-keys.md): Keys used to get values from the user information dictionary of the [ALAssetsLibraryChangedNotification](alassetslibrarychangednotification.md) notification.
- [Error domain](error-domain.md): Constant for the AssetsLibrary domain.
- [Error codes](error-codes.md): AssetsLibrary-related error codes
