> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/posterimage

# posterImage

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns the group’s poster image

## Declaration

```objectivec
- (CGImageRef) posterImage;
```

<a id="return-value"></a>

## Return Value

The group’s poster image.

<a id="Discussion"></a>

## Discussion

The image is returned in the correct orientation (that is, “pointing up”—you shouldn’t have to rotate the image).

## See Also

### Accessing properties

- [valueForProperty:](valueforproperty_.md): Deprecated. Returns the group’s value for a given property.
