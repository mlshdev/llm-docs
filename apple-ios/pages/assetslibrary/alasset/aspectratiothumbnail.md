> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alasset/aspectratiothumbnail

# aspectRatioThumbnail

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns an aspect ratio thumbnail of the asset.

## Declaration

```objectivec
- (CGImageRef) aspectRatioThumbnail;
```

<a id="return-value"></a>

## Return Value

An aspect ratio thumbnail of the asset.

<a id="Discussion"></a>

## Discussion

Returns a CGImage with an aspect ratio thumbnail of the asset. The size of the thumbnail is the appropriate size for the platform, and in the correct orientation.

This method returns `NULL` for assets from a shared photo stream that are not yet available locally. If the asset becomes available in the future, an [ALAssetsLibraryChangedNotification](../alassetslibrarychangednotification.md) notification is posted.

## See Also

### Accessing representations

- [defaultRepresentation](defaultrepresentation.md): Deprecated. Returns an asset representation object for the default representation.
- [representationForUTI:](representationforuti_.md): Deprecated. Returns an asset representation object for a given representation UTI.
- [thumbnail](thumbnail.md): Deprecated. Returns a thumbnail representation of the asset.
