> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/editable

# editable

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Property

Indicates whether the asset is editable.

## Declaration

```objectivec
@property (nonatomic, readonly, getter=isEditable) BOOL editable;
```

<a id="Discussion"></a>

## Discussion

The property value is [true](https://developer.apple.com/documentation/swift/true) if the application is able to edit the asset, and [false](https://developer.apple.com/documentation/swift/false) if the application is not able to edit the asset. Applications are only allowed to edit assets that they originally wrote.

## See Also

### Asset properties

- [valueForProperty:](valueforproperty_.md): Deprecated. Returns the value for a given property.
- [originalAsset](originalasset.md): Deprecated. The original version of the asset.
