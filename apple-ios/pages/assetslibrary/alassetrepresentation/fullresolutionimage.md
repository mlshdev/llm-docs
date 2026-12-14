> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/fullresolutionimage

# fullResolutionImage

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns a CGImage representation of the asset.

## Declaration

```objectivec
- (CGImageRef) fullResolutionImage;
```

<a id="return-value"></a>

## Return Value

A `CGImage` representation of the asset, or `NULL` if a CGImage representation could not be generated.

<a id="Discussion"></a>

## Discussion

This method returns the biggest, best representation available.

To create a correctly-rotated UIImage object from the CGImage, you use [imageWithCGImage:scale:orientation:](https://developer.apple.com/documentation/uikit/uiimage/imagewithcgimage:scale:orientation:) or [initWithCGImage:scale:orientation:](https://developer.apple.com/documentation/uikit/uiimage/init%28cgimage:scale:orientation:%29-2ouhh), passing the values of [orientation](orientation.md) and [scale](scale.md).

> **Note**

>  In iOS 8 and later, use the Photos framework to access different versions and sizes of a photo asset. See [PHImageManager](https://developer.apple.com/documentation/photos/phimagemanager).

## See Also

### Getting image representations

- [CGImageWithOptions:](cgimagewithoptions_.md): Deprecated. Returns a full resolution CGImage of the representation.
- [fullScreenImage](fullscreenimage.md): Deprecated. Returns a CGImage of the representation that is appropriate for displaying full screen.
