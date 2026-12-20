> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrary/writevideoatpathtosavedphotosalbum:completionblock:

# writeVideoAtPathToSavedPhotosAlbum:completionBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Saves a video identified by a given URL to the Saved Photos album.

## Declaration

```objectivec
- (void) writeVideoAtPathToSavedPhotosAlbum:(NSURL *) videoPathURL completionBlock:(ALAssetsLibraryWriteVideoCompletionBlock) completionBlock;
```

## Parameters

- `videoPathURL`: An URL that points to a video file.
- `completionBlock`: The block invoked after the save operation completes.

  For a description of the block, see [ALAssetsLibraryWriteVideoCompletionBlock](../alassetslibrarywritevideocompletionblock.md).

<a id="Discussion"></a>

## Discussion

> **Important**

>  You can call this method from synchronous code using a completion handler, as shown on this page, or you can call it as an asynchronous method that has the following declaration:
>
> ```swift
> func writeVideoAtPath(toSavedPhotosAlbum videoPathURL: URL!) async throws -> URL?
> ```
>
> For information about concurrency and asynchronous code in Swift, see [Calling Objective-C APIs Asynchronously](https://developer.apple.com/documentation/swift/calling-objective-c-apis-asynchronously).

## See Also

### Saving assets

- [videoAtPathIsCompatibleWithSavedPhotosAlbum:](videoatpathiscompatiblewithsavedphotosalbum_.md): Deprecated. Returns a Boolean value that indicates whether a video identified by a given URL is compatible with the Saved Photos album.
- [writeImageToSavedPhotosAlbum:orientation:completionBlock:](writeimagetosavedphotosalbum_orientation_completionblock_.md): Deprecated. Saves a given image to the Saved Photos album.
- [writeImageDataToSavedPhotosAlbum:metadata:completionBlock:](writeimagedatatosavedphotosalbum_metadata_completionblock_.md): Deprecated. Writes given image data and metadata to the Photos Album.
- [writeImageToSavedPhotosAlbum:metadata:completionBlock:](writeimagetosavedphotosalbum_metadata_completionblock_.md): Deprecated. Writes a given image and metadata to the Photos Album.
