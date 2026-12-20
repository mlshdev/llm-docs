> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/numberofassets

# numberOfAssets

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns the number of assets in the group that match the current filter.

## Declaration

```objectivec
- (NSInteger) numberOfAssets;
```

<a id="return-value"></a>

## Return Value

The number of assets in the group that match the current filter. If no filter is set, returns the count of all assets in the group.

<a id="Discussion"></a>

## Discussion

## See Also

### Filtering

- [setAssetsFilter:](setassetsfilter_.md): Deprecated. Sets the filter for the group.
