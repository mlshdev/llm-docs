> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/dimensions

# dimensions

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns the representation’s dimensions.

## Declaration

```objectivec
- (CGSize) dimensions;
```

<a id="return-value"></a>

## Return Value

The representation’s dimensions.

<a id="Discussion"></a>

## Discussion

If the representation doesn’t have valid dimensions, this method will return [CGSizeZero](https://developer.apple.com/documentation/coregraphics/cgsizezero).

## See Also

### Getting image attributes

- [orientation](orientation.md): Deprecated. Returns the representation’s orientation.
- [scale](scale.md): Deprecated. Returns the representation’s scale.
- [filename](filename.md): Deprecated. Returns a string representing the filename of the representation on disk.
