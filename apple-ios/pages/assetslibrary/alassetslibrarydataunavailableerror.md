> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrarydataunavailableerror

# ALAssetsLibraryDataUnavailableError (Swift)

**Framework:** Assets Library  
**Kind:** Global Variable  
**Availability:** iOS 4.0+ · iPadOS 4.0+ · Mac Catalyst 14.0+

The data was not available.

## Declaration

```swift
var ALAssetsLibraryDataUnavailableError: Int { get }
```

<a id="Discussion"></a>

## Discussion

This error may be returned in the [ALAssetsLibraryAccessFailureBlock](alassetslibraryaccessfailureblock.md) for [enumerateGroupsWithTypes:usingBlock:failureBlock:](alassetslibrary/enumerategroupswithtypes_usingblock_failureblock_.md) and [assetForURL:resultBlock:failureBlock:](alassetslibrary/assetforurl_resultblock_failureblock_.md); and in the completion blocks for [writeImageToSavedPhotosAlbum:orientation:completionBlock:](alassetslibrary/writeimagetosavedphotosalbum_orientation_completionblock_.md) and [writeImageToSavedPhotosAlbum:orientation:completionBlock:](alassetslibrary/writeimagetosavedphotosalbum_orientation_completionblock_.md); as well as in the completion selector for [UIImageWriteToSavedPhotosAlbum(\_:\_:\_:\_:)](https://developer.apple.com/documentation/uikit/uiimagewritetosavedphotosalbum%28_:_:_:_:%29) and [UISaveVideoAtPathToSavedPhotosAlbum(\_:\_:\_:\_:)](https://developer.apple.com/documentation/uikit/uisavevideoatpathtosavedphotosalbum%28_:_:_:_:%29).

## See Also

### Constants

- [ALAssetsLibraryUnknownError](alassetslibraryunknownerror.md): Deprecated. The reason for the error is unknown.
- [ALAssetsLibraryWriteFailedError](alassetslibrarywritefailederror.md): Deprecated. The attempt to write data failed.
- [ALAssetsLibraryWriteBusyError](alassetslibrarywritebusyerror.md): Deprecated. Writing was already busy when the attempt to write was made.
- [ALAssetsLibraryWriteInvalidDataError](alassetslibrarywriteinvaliddataerror.md): Deprecated. The data was invalid.
- [ALAssetsLibraryWriteIncompatibleDataError](alassetslibrarywriteincompatibledataerror.md): Deprecated. The data contained incompatible data.
- [ALAssetsLibraryWriteDataEncodingError](alassetslibrarywritedataencodingerror.md): Deprecated. The data contained data with the wrong encoding.
- [ALAssetsLibraryWriteDiskSpaceError](alassetslibrarywritediskspaceerror.md): Deprecated. There was not enough space on the disk to write the data.
- [ALAssetsLibraryAccessUserDeniedError](alassetslibraryaccessuserdeniederror.md): Deprecated. The user denied access to the library.
- [ALAssetsLibraryAccessGloballyDeniedError](alassetslibraryaccessgloballydeniederror.md): Deprecated. Access to the library was denied globally.

# ALAssetsLibraryDataUnavailableError (Objective-C)

**Framework:** Assets Library  
**Kind:** Enumeration Case

The data was not available.

## Declaration

```objectivec
ALAssetsLibraryDataUnavailableError
```

<a id="Discussion"></a>

## Discussion

This error may be returned in the [ALAssetsLibraryAccessFailureBlock](alassetslibraryaccessfailureblock.md) for [enumerateGroupsWithTypes:usingBlock:failureBlock:](alassetslibrary/enumerategroupswithtypes_usingblock_failureblock_.md) and [assetForURL:resultBlock:failureBlock:](alassetslibrary/assetforurl_resultblock_failureblock_.md); and in the completion blocks for [writeImageToSavedPhotosAlbum:orientation:completionBlock:](alassetslibrary/writeimagetosavedphotosalbum_orientation_completionblock_.md) and [writeImageToSavedPhotosAlbum:orientation:completionBlock:](alassetslibrary/writeimagetosavedphotosalbum_orientation_completionblock_.md); as well as in the completion selector for [UIImageWriteToSavedPhotosAlbum](https://developer.apple.com/documentation/uikit/uiimagewritetosavedphotosalbum%28_:_:_:_:%29) and [UISaveVideoAtPathToSavedPhotosAlbum](https://developer.apple.com/documentation/uikit/uisavevideoatpathtosavedphotosalbum%28_:_:_:_:%29).

## See Also

### Constants

- [ALAssetsLibraryUnknownError](alassetslibraryunknownerror.md): Deprecated. The reason for the error is unknown.
- [ALAssetsLibraryWriteFailedError](alassetslibrarywritefailederror.md): Deprecated. The attempt to write data failed.
- [ALAssetsLibraryWriteBusyError](alassetslibrarywritebusyerror.md): Deprecated. Writing was already busy when the attempt to write was made.
- [ALAssetsLibraryWriteInvalidDataError](alassetslibrarywriteinvaliddataerror.md): Deprecated. The data was invalid.
- [ALAssetsLibraryWriteIncompatibleDataError](alassetslibrarywriteincompatibledataerror.md): Deprecated. The data contained incompatible data.
- [ALAssetsLibraryWriteDataEncodingError](alassetslibrarywritedataencodingerror.md): Deprecated. The data contained data with the wrong encoding.
- [ALAssetsLibraryWriteDiskSpaceError](alassetslibrarywritediskspaceerror.md): Deprecated. There was not enough space on the disk to write the data.
- [ALAssetsLibraryAccessUserDeniedError](alassetslibraryaccessuserdeniederror.md): Deprecated. The user denied access to the library.
- [ALAssetsLibraryAccessGloballyDeniedError](alassetslibraryaccessgloballydeniederror.md): Deprecated. Access to the library was denied globally.
