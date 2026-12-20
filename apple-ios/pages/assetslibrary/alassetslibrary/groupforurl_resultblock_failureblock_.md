> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrary/groupforurl:resultblock:failureblock:

# groupForURL:resultBlock:failureBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns an assets group in the result block for a URL previously retrieved from an `ALAssetsGroup` object.

## Declaration

```objectivec
- (void) groupForURL:(NSURL *) groupURL resultBlock:(ALAssetsLibraryGroupResultBlock) resultBlock failureBlock:(ALAssetsLibraryAccessFailureBlock) failureBlock;
```

## Parameters

- `groupURL`: The URL for an `ALAssetsGroup` object.
- `resultBlock`: The block invoked after the access operation completes.

  For a description of the block, see [ALAssetsLibraryAccessFailureBlock](../alassetslibraryaccessfailureblock.md).
- `failureBlock`: The block to invoke if the access operation fails—for example, if the user denies access to the application.

  For a description of the block, see [ALAssetsGroupFaces](../alassetsgroupfaces.md).

<a id="Discussion"></a>

## Discussion

This method is asynchronous: it returns immediately. You should perform whatever work you want with the assets group in `resultBlock`.

This method is asynchronous. When the assets group is requested, the user may be asked to confirm the application’s access to the data; the method, though, returns immediately. You should perform whatever work you want with the asset group in `resultBlock`.

If the user denies access to the application, or if no application is allowed to access the data, or if the data is currently unavailable, the failure block is called.

## See Also

### Managing asset groups

- [addAssetsGroupAlbumWithName:resultBlock:failureBlock:](addassetsgroupalbumwithname_resultblock_failureblock_.md): Deprecated. Adds a new assets group to the library.
