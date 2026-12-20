> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrary/videoatpathiscompatiblewithsavedphotosalbum:

# videoAtPathIsCompatibleWithSavedPhotosAlbum:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns a Boolean value that indicates whether a video identified by a given URL is compatible with the Saved Photos album.

## Declaration

```objectivec
- (BOOL) videoAtPathIsCompatibleWithSavedPhotosAlbum:(NSURL *) videoPathURL;
```

## Parameters

- `videoPathURL`: An URL that points to a video file.

<a id="return-value"></a>

## Return Value

[true](https://developer.apple.com/documentation/swift/true) if the video identified by `videoPathURL` is compatible with the Saved Photos album, otherwise [false](https://developer.apple.com/documentation/swift/false).

<a id="Discussion"></a>

## Discussion

This method returns the same value as [UIVideoAtPathIsCompatibleWithSavedPhotosAlbum](https://developer.apple.com/documentation/uikit/uivideoatpathiscompatiblewithsavedphotosalbum%28_:%29) would for the same URL.

## See Also

### Saving assets

- [writeVideoAtPathToSavedPhotosAlbum:completionBlock:](writevideoatpathtosavedphotosalbum_completionblock_.md): Deprecated. Saves a video identified by a given URL to the Saved Photos album.
- [writeImageToSavedPhotosAlbum:orientation:completionBlock:](writeimagetosavedphotosalbum_orientation_completionblock_.md): Deprecated. Saves a given image to the Saved Photos album.
- [writeImageDataToSavedPhotosAlbum:metadata:completionBlock:](writeimagedatatosavedphotosalbum_metadata_completionblock_.md): Deprecated. Writes given image data and metadata to the Photos Album.
- [writeImageToSavedPhotosAlbum:metadata:completionBlock:](writeimagetosavedphotosalbum_metadata_completionblock_.md): Deprecated. Writes a given image and metadata to the Photos Album.
