> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/addasset:

# addAsset:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Adds an existing asset to the receiver.

## Declaration

```objectivec
- (BOOL) addAsset:(ALAsset *) asset;
```

## Parameters

- `asset`: The asset to add to the receiver.

<a id="return-value"></a>

## Return Value

[true](https://developer.apple.com/documentation/swift/true) if `asset` was added successfully, otherwise [false](https://developer.apple.com/documentation/swift/false).

<a id="Discussion"></a>

## Discussion

The method may fail (return [false](https://developer.apple.com/documentation/swift/false)) if the group is not editable, or if the asset could not be added to the group.

You should check the [editable](editable.md) property of the group to see if it is possible to add an asset to the group.

## See Also

### Adding assets

- [editable](editable.md): Deprecated. Indicates whether the application can edit the group.
