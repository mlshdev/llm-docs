> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetorientation

# ALAssetOrientation

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Enumeration

Constants to indicate the orientation of an asset.

## Declaration

```objectivec
enum ALAssetOrientation : NSInteger;
```

## Topics

### Constants

- [ALAssetOrientationUp](alassetorientation/alassetorientationup.md): Deprecated. Indicates that the picture is in its default orientation.
- [ALAssetOrientationDown](alassetorientation/alassetorientationdown.md): Deprecated. Indicates that the picture has been rotated through 180 degrees with respect to the up orientation.
- [ALAssetOrientationLeft](alassetorientation/alassetorientationleft.md): Deprecated. Indicates that the picture has been rotated through 90 degrees counter-clockwise with respect to the up orientation.
- [ALAssetOrientationRight](alassetorientation/alassetorientationright.md): Deprecated. Indicates that the picture has been rotated through 90 degrees clockwise with respect to the up orientation.
- [ALAssetOrientationUpMirrored](alassetorientation/alassetorientationupmirrored.md): Deprecated. Indicates that the picture has been flipped horizontally with respect to the up orientation.
- [ALAssetOrientationDownMirrored](alassetorientation/alassetorientationdownmirrored.md): Deprecated. Indicates that the picture has been rotated through 180 degrees with respect to up orientation, and then flipped horizontally.
- [ALAssetOrientationLeftMirrored](alassetorientation/alassetorientationleftmirrored.md): Deprecated. Indicates that the picture has been rotated through 90 degrees counter-clockwise with respect to the up orientation, and then flipped vertically.
- [ALAssetOrientationRightMirrored](alassetorientation/alassetorientationrightmirrored.md): Deprecated. Indicates that the picture has been rotated through 90 degrees clockwise with respect to the up orientation and then flipped vertically.

## See Also

### Constants

- [ALAssetsGroupType](alassetsgrouptype.md): Deprecated. A bitfield to identify types of asset.
- [Types of asset](types-of-asset.md): Constants to identify types of asset.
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
