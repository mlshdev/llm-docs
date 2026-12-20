> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrary/writeimagetosavedphotosalbum:orientation:completionblock:

# writeImageToSavedPhotosAlbum:orientation:completionBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Saves a given image to the Saved Photos album.

## Declaration

```objectivec
- (void) writeImageToSavedPhotosAlbum:(CGImageRef) imageRef orientation:(ALAssetOrientation) orientation completionBlock:(ALAssetsLibraryWriteImageCompletionBlock) completionBlock;
```

## Parameters

- `imageRef`: The image to save to the Saved Photos album.
- `orientation`: The orientation at which to save the image.
- `completionBlock`: The block invoked after the save operation completes.

  For a description of the block, see [ALAssetsLibraryWriteImageCompletionBlock](../alassetslibrarywriteimagecompletionblock.md).

<a id="Discussion"></a>

## Discussion

> **Important**

>  You can call this method from synchronous code using a completion handler, as shown on this page, or you can call it as an asynchronous method that has the following declaration:
>
> ```swift
> func writeImage(toSavedPhotosAlbum imageRef: CGImage!, orientation: ALAssetOrientation) async throws -> URL?
> ```
>
> For information about concurrency and asynchronous code in Swift, see [Calling Objective-C APIs Asynchronously](https://developer.apple.com/documentation/swift/calling-objective-c-apis-asynchronously).

If you want to save a [UIImage](https://developer.apple.com/documentation/uikit/uiimage) object, you can use the `UIImage` method [CGImage](https://developer.apple.com/documentation/uikit/uiimage/cgimage) to get a `CGImageRef`, and cast the image’s [imageOrientation](https://developer.apple.com/documentation/uikit/uiimage/imageorientation) to `ALAssetOrientation`.

## See Also

### Saving assets

- [writeVideoAtPathToSavedPhotosAlbum:completionBlock:](writevideoatpathtosavedphotosalbum_completionblock_.md): Deprecated. Saves a video identified by a given URL to the Saved Photos album.
- [videoAtPathIsCompatibleWithSavedPhotosAlbum:](videoatpathiscompatiblewithsavedphotosalbum_.md): Deprecated. Returns a Boolean value that indicates whether a video identified by a given URL is compatible with the Saved Photos album.
- [writeImageDataToSavedPhotosAlbum:metadata:completionBlock:](writeimagedatatosavedphotosalbum_metadata_completionblock_.md): Deprecated. Writes given image data and metadata to the Photos Album.
- [writeImageToSavedPhotosAlbum:metadata:completionBlock:](writeimagetosavedphotosalbum_metadata_completionblock_.md): Deprecated. Writes a given image and metadata to the Photos Album.
