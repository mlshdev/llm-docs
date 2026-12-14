> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/writemodifiedvideoatpathtosavedphotosalbum:completionblock:

# writeModifiedVideoAtPathToSavedPhotosAlbum:completionBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Saves the video at a specified path to the Saved Photos album.

## Declaration

```objectivec
- (void) writeModifiedVideoAtPathToSavedPhotosAlbum:(NSURL *) videoPathURL completionBlock:(ALAssetsLibraryWriteVideoCompletionBlock) completionBlock;
```

## Parameters

- `videoPathURL`: An URL that specifies the location of video data.
- `completionBlock`: The block invoked after the save operation completes.

<a id="Discussion"></a>

## Discussion

> **Important**

>  You can call this method from synchronous code using a completion handler, as shown on this page, or you can call it as an asynchronous method that has the following declaration:
>
> ```swift
> func writeModifiedVideoAtPath(toSavedPhotosAlbum videoPathURL: URL!) async throws -> URL?
> ```
>
> For information about concurrency and asynchronous code in Swift, see [Calling Objective-C APIs Asynchronously](https://developer.apple.com/documentation/swift/calling-objective-c-apis-asynchronously).

This method saves the video at `videoPathURL` to the Saved Photos album as a new asset that is considered a modified version of the receiver.

## See Also

### Saving to the Saved Photos album

- [writeModifiedImageDataToSavedPhotosAlbum:metadata:completionBlock:](writemodifiedimagedatatosavedphotosalbum_metadata_completionblock_.md): Deprecated. Saves image data to the Saved Photos album.
