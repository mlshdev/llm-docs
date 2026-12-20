> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrarygroupsenumerationresultsblock

# ALAssetsLibraryGroupsEnumerationResultsBlock

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Type Alias

Signature for the block executed when a match is found during enumeration using [enumerateGroupsWithTypes:usingBlock:failureBlock:](alassetslibrary/enumerategroupswithtypes_usingblock_failureblock_.md).

## Declaration

```objectivec
typedef void (^)(ALAssetsGroup *, _Bool *) ALAssetsLibraryGroupsEnumerationResultsBlock;
```

<a id="Discussion"></a>

## Discussion

The block parameters are defined as follows:

- **group**: The current asset group in the enumeration.
- **stop**: A pointer to a boolean value; set the value to [true](https://developer.apple.com/documentation/swift/true) to stop enumeration.

## See Also

### Constants

- [ALAssetsGroupType](alassetsgrouptype.md): Deprecated. A bitfield to identify types of asset.
- [Types of asset](types-of-asset.md): Constants to identify types of asset.
- [ALAssetOrientation](alassetorientation.md): Deprecated. Constants to indicate the orientation of an asset.
- [ALAssetsLibraryAssetForURLResultBlock](alassetslibraryassetforurlresultblock.md): Deprecated. Signature for the block executed if the user has granted access to the caller to access the data managed by the framework in [assetForURL:resultBlock:failureBlock:](alassetslibrary/assetforurl_resultblock_failureblock_.md).
- [ALAssetsLibraryWriteImageCompletionBlock](alassetslibrarywriteimagecompletionblock.md): Deprecated. Signature for the block executed when [writeImageToSavedPhotosAlbum:orientation:completionBlock:](alassetslibrary/writeimagetosavedphotosalbum_orientation_completionblock_.md) completes.
- [ALAssetsLibraryWriteVideoCompletionBlock](alassetslibrarywritevideocompletionblock.md): Deprecated. Signature for the block executed when [writeVideoAtPathToSavedPhotosAlbum:completionBlock:](alassetslibrary/writevideoatpathtosavedphotosalbum_completionblock_.md) completes.
- [ALAssetsLibraryAccessFailureBlock](alassetslibraryaccessfailureblock.md): Deprecated. Signature for the block executed if the user does not grant access to the caller to access the data managed by the framework.
- [ALAssetsLibraryGroupResultBlock](alassetslibrarygroupresultblock.md): Deprecated. Signature for the block executed if the user grants access to the caller to access the data managed by the framework..
- [ALAuthorizationStatus](alauthorizationstatus.md): Deprecated. Constants to indicate authorization status.
- [Notification keys](notification-keys.md): Keys used to get values from the user information dictionary of the [ALAssetsLibraryChangedNotification](alassetslibrarychangednotification.md) notification.
- [Error domain](error-domain.md): Constant for the AssetsLibrary domain.
- [Error codes](error-codes.md): AssetsLibrary-related error codes
