> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/filename

# filename

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns a string representing the filename of the representation on disk.

## Declaration

```objectivec
- (NSString *) filename;
```

<a id="return-value"></a>

## Return Value

A string representing the filename of the representation on disk.

<a id="Discussion"></a>

## Discussion

For representations synced from iTunes, this will be the filename of the representation on the host.

## See Also

### Getting image attributes

- [orientation](orientation.md): Deprecated. Returns the representation’s orientation.
- [scale](scale.md): Deprecated. Returns the representation’s scale.
- [dimensions](dimensions.md): Deprecated. Returns the representation’s dimensions.
