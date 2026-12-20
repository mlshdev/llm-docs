> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/valueforproperty:

# valueForProperty:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns the value for a given property.

## Declaration

```objectivec
- (id) valueForProperty:(NSString *) property;
```

## Parameters

- `property`: The property for which you want the value. For valid keys, see [Property keys](../property-keys.md).

<a id="return-value"></a>

## Return Value

The value for `property`. If `property` is not a valid key, returns [ALErrorInvalidProperty](../alerrorinvalidproperty.md).

## See Also

### Asset properties

- [editable](editable.md): Deprecated. Indicates whether the asset is editable.
- [originalAsset](originalasset.md): Deprecated. The original version of the asset.
