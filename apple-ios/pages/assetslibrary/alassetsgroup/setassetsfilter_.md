> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/setassetsfilter:

# setAssetsFilter:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Sets the filter for the group.

## Declaration

```objectivec
- (void) setAssetsFilter:(ALAssetsFilter *) filter;
```

## Parameters

- `filter`: The filter for the group.

<a id="Discussion"></a>

## Discussion

This method sets the filter the group; it does not execute the filter. The filter is applied when you invoke [numberOfAssets](numberofassets.md) or enumerate the contents.

If you don’t set the filter, or set it to `nil`, the enumeration returns all the assets in the group.

<a id="Special-considerations"></a>

### Special considerations

Only one filter is active at a time. Any enumeration currently in flight continues to completion using the previous filter.

## See Also

### Filtering

- [numberOfAssets](numberofassets.md): Deprecated. Returns the number of assets in the group that match the current filter.
