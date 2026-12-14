> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/originalasset

# originalAsset

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Property

The original version of the asset.

## Declaration

```objectivec
@property (nonatomic, readonly) ALAsset * originalAsset;
```

<a id="Discussion"></a>

## Discussion

The property value is the original asset if the receiver was saved as a modified version of an asset. The property value is `nil` if the asset was not saved as a modified version of another asset.

## See Also

### Asset properties

- [valueForProperty:](valueforproperty_.md): Deprecated. Returns the value for a given property.
- [editable](editable.md): Deprecated. Indicates whether the asset is editable.
