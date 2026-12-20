> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/editable

# editable

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Property

Indicates whether the application can edit the group.

## Declaration

```objectivec
@property (nonatomic, readonly, getter=isEditable) BOOL editable;
```

<a id="Discussion"></a>

## Discussion

The value of the property is [true](https://developer.apple.com/documentation/swift/true) if the application is able to edit the group, otherwise it is [false](https://developer.apple.com/documentation/swift/false).

## See Also

### Adding assets

- [addAsset:](addasset_.md): Deprecated. Adds an existing asset to the receiver.
