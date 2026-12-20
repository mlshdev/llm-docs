> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/defaultrepresentation

# defaultRepresentation

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns an asset representation object for the default representation.

## Declaration

```objectivec
- (ALAssetRepresentation *) defaultRepresentation;
```

<a id="return-value"></a>

## Return Value

An asset representation object for the default representation.

<a id="Discussion"></a>

## Discussion

This method returns `nil` for assets from a shared photo stream that are not yet available locally. If the asset becomes available in the future, an [ALAssetsLibraryChangedNotification](../alassetslibrarychangednotification.md) notification is posted.

## See Also

### Accessing representations

- [representationForUTI:](representationforuti_.md): Deprecated. Returns an asset representation object for a given representation UTI.
- [thumbnail](thumbnail.md): Deprecated. Returns a thumbnail representation of the asset.
- [aspectRatioThumbnail](aspectratiothumbnail.md): Deprecated. Returns an aspect ratio thumbnail of the asset.
