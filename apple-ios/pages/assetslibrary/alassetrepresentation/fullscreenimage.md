> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/fullscreenimage

# fullScreenImage

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns a CGImage of the representation that is appropriate for displaying full screen.

## Declaration

```objectivec
- (CGImageRef) fullScreenImage;
```

<a id="return-value"></a>

## Return Value

A CGImage of the representation that is appropriate for displaying full screen, or `NULL` if a CGImage representation could not be generated.

<a id="Discussion"></a>

## Discussion

The dimensions of the image are dependent on the device your application is running on; the dimensions may not, however, exactly match the dimensions of the screen.

In iOS 5 and later, this method returns a fully cropped, rotated, and adjusted image—exactly as a user would see in Photos or in the image picker.

> **Note**

>  In iOS 8 and later, use the Photos framework to access different versions and sizes of a photo asset. See [PHImageManager](https://developer.apple.com/documentation/photos/phimagemanager).

## See Also

### Getting image representations

- [CGImageWithOptions:](cgimagewithoptions_.md): Deprecated. Returns a full resolution CGImage of the representation.
- [fullResolutionImage](fullresolutionimage.md): Deprecated. Returns a CGImage representation of the asset.
