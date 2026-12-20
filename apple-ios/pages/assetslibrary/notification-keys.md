> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/notification-keys

# Notification keys (Swift)

**Framework:** Assets Library  
**Kind:** API Collection

Keys used to get values from the user information dictionary of the [ALAssetsLibraryChangedNotification](alassetslibrarychangednotification.md) notification.

<a id="overview"></a>

## Overview

Assets that are modified use the [ALAssetLibraryUpdatedAssetsKey](alassetlibraryupdatedassetskey.md) key. Assets that are inserted or deleted use the [ALAssetLibraryUpdatedAssetGroupsKey](alassetlibraryupdatedassetgroupskey.md) key for the asset group that contains the asset.

Assets and asset groups that have no strong references are omitted from the notification’s user information dictionary.

## See Also

### Constants

- [Types of asset](types-of-asset.md): Constants to identify types of asset.
- [Error domain](error-domain.md): Constant for the AssetsLibrary domain.
- [Error codes](error-codes.md): AssetsLibrary-related error codes

# Notification keys (Objective-C)

**Framework:** Assets Library  
**Kind:** API Collection

Keys used to get values from the user information dictionary of the [ALAssetsLibraryChangedNotification](alassetslibrarychangednotification.md) notification.

<a id="overview"></a>

## Overview

Assets that are modified use the [ALAssetLibraryUpdatedAssetsKey](alassetlibraryupdatedassetskey.md) key. Assets that are inserted or deleted use the [ALAssetLibraryUpdatedAssetGroupsKey](alassetlibraryupdatedassetgroupskey.md) key for the asset group that contains the asset.

Assets and asset groups that have no strong references are omitted from the notification’s user information dictionary.

## Topics

### Constants

- [ALAssetLibraryUpdatedAssetsKey](alassetlibraryupdatedassetskey.md): Deprecated. Value is a set of [NSURL](https://developer.apple.com/documentation/foundation/nsurl) objects identifying the assets that were updated.
- [ALAssetLibraryInsertedAssetGroupsKey](alassetlibraryinsertedassetgroupskey.md): Deprecated. Value is a set of [NSURL](https://developer.apple.com/documentation/foundation/nsurl) objects identifying the assets that were inserted.
- [ALAssetLibraryUpdatedAssetGroupsKey](alassetlibraryupdatedassetgroupskey.md): Deprecated. Value is a set of [NSURL](https://developer.apple.com/documentation/foundation/nsurl) objects identifying the asset groups that were updated.
- [ALAssetLibraryDeletedAssetGroupsKey](alassetlibrarydeletedassetgroupskey.md): Deprecated. Value is a set of [NSURL](https://developer.apple.com/documentation/foundation/nsurl) objects identifying the asset groups that were deleted.

## See Also

### Constants

- [ALAssetsGroupType](alassetsgrouptype.md): Deprecated. A bitfield to identify types of asset.
- [Types of asset](types-of-asset.md): Constants to identify types of asset.
- [ALAssetOrientation](alassetorientation.md): Deprecated. Constants to indicate the orientation of an asset.
- [ALAssetsLibraryGroupsEnumerationResultsBlock](alassetslibrarygroupsenumerationresultsblock.md): Deprecated. Signature for the block executed when a match is found during enumeration using [enumerateGroupsWithTypes:usingBlock:failureBlock:](alassetslibrary/enumerategroupswithtypes_usingblock_failureblock_.md).
- [ALAssetsLibraryAssetForURLResultBlock](alassetslibraryassetforurlresultblock.md): Deprecated. Signature for the block executed if the user has granted access to the caller to access the data managed by the framework in [assetForURL:resultBlock:failureBlock:](alassetslibrary/assetforurl_resultblock_failureblock_.md).
- [ALAssetsLibraryWriteImageCompletionBlock](alassetslibrarywriteimagecompletionblock.md): Deprecated. Signature for the block executed when [writeImageToSavedPhotosAlbum:orientation:completionBlock:](alassetslibrary/writeimagetosavedphotosalbum_orientation_completionblock_.md) completes.
- [ALAssetsLibraryWriteVideoCompletionBlock](alassetslibrarywritevideocompletionblock.md): Deprecated. Signature for the block executed when [writeVideoAtPathToSavedPhotosAlbum:completionBlock:](alassetslibrary/writevideoatpathtosavedphotosalbum_completionblock_.md) completes.
- [ALAssetsLibraryAccessFailureBlock](alassetslibraryaccessfailureblock.md): Deprecated. Signature for the block executed if the user does not grant access to the caller to access the data managed by the framework.
- [ALAssetsLibraryGroupResultBlock](alassetslibrarygroupresultblock.md): Deprecated. Signature for the block executed if the user grants access to the caller to access the data managed by the framework..
- [ALAuthorizationStatus](alauthorizationstatus.md): Deprecated. Constants to indicate authorization status.
- [Error domain](error-domain.md): Constant for the AssetsLibrary domain.
- [Error codes](error-codes.md): AssetsLibrary-related error codes
