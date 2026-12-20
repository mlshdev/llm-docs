> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/metadata

# metadata

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns a dictionary of dictionaries of metadata for the representation.

## Declaration

```objectivec
- (NSDictionary *) metadata;
```

<a id="return-value"></a>

## Return Value

A dictionary of dictionaries of metadata for the representation. Returns `nil` if the representation is one that the system cannot interpret.

<a id="Discussion"></a>

## Discussion

The returned dictionary holds the same values that would be returned by [CGImageSourceCopyPropertiesAtIndex](https://developer.apple.com/documentation/imageio/cgimagesourcecopypropertiesatindex%28_:_:_:%29).

## See Also

### Getting metadata

- [UTI](uti.md): Deprecated. Returns the representation’s UTI.
