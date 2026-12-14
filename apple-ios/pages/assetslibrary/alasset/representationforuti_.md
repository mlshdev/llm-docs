> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/representationforuti:

# representationForUTI:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns an asset representation object for a given representation UTI.

## Declaration

```objectivec
- (ALAssetRepresentation *) representationForUTI:(NSString *) representationUTI;
```

## Parameters

- `representationUTI`: A UTI describing a representation for the asset.

<a id="return-value"></a>

## Return Value

An an asset representation object for the representation specified by `representationUTI`, or `nil` if the asset does not support the representation.

<a id="Discussion"></a>

## Discussion

This method returns `nil` for assets from a shared photo stream that are not yet available locally. If the asset becomes available in the future, an [ALAssetsLibraryChangedNotification](../alassetslibrarychangednotification.md) notification is posted.

## See Also

### Accessing representations

- [defaultRepresentation](defaultrepresentation.md): Deprecated. Returns an asset representation object for the default representation.
- [thumbnail](thumbnail.md): Deprecated. Returns a thumbnail representation of the asset.
- [aspectRatioThumbnail](aspectratiothumbnail.md): Deprecated. Returns an aspect ratio thumbnail of the asset.
