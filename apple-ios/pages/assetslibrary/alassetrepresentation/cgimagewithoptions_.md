> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/cgimagewithoptions:

# CGImageWithOptions:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns a full resolution CGImage of the representation.

## Declaration

```objectivec
- (CGImageRef) CGImageWithOptions:(NSDictionary *) options;
```

## Parameters

- `options`: A dictionary of options as described for [CGImageSourceCreateWithData](https://developer.apple.com/documentation/imageio/cgimagesourcecreatewithdata%28_:_:%29) or [CGImageSourceCreateWithURL](https://developer.apple.com/documentation/imageio/cgimagesourcecreatewithurl%28_:_:%29).

<a id="return-value"></a>

## Return Value

A full resolution CGImage of the representation.

<a id="Discussion"></a>

## Discussion

This method provides a convenient way to obtain a CGImage representation of an asset. This method returns the biggest, best representation available.

> **Note**

>  In iOS 8 and later, use the Photos framework to access different versions and sizes of a photo asset. See [PHImageManager](https://developer.apple.com/documentation/photos/phimagemanager).

## See Also

### Getting image representations

- [fullResolutionImage](fullresolutionimage.md): Deprecated. Returns a CGImage representation of the asset.
- [fullScreenImage](fullscreenimage.md): Deprecated. Returns a CGImage of the representation that is appropriate for displaying full screen.
