> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/thumbnail

# thumbnail

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns a thumbnail representation of the asset.

## Declaration

```objectivec
- (CGImageRef) thumbnail;
```

<a id="return-value"></a>

## Return Value

A thumbnail representation of the asset.

<a id="Discussion"></a>

## Discussion

The size of the thumbnail is the appropriate for the platform. The image is returned in the correct orientation (that is, “pointing up”—you shouldn’t have to rotate the image).

This method returns `NULL` for assets from a shared photo stream that are not yet available locally. If the asset becomes available in the future, an [ALAssetsLibraryChangedNotification](../alassetslibrarychangednotification.md) notification is posted.

## See Also

### Accessing representations

- [defaultRepresentation](defaultrepresentation.md): Deprecated. Returns an asset representation object for the default representation.
- [representationForUTI:](representationforuti_.md): Deprecated. Returns an asset representation object for a given representation UTI.
- [aspectRatioThumbnail](aspectratiothumbnail.md): Deprecated. Returns an aspect ratio thumbnail of the asset.
