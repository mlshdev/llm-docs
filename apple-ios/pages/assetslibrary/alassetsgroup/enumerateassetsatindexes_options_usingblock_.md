> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/enumerateassetsatindexes:options:usingblock:

# enumerateAssetsAtIndexes:options:usingBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Invokes a given block using each of the assets in the group at specified indexes.

## Declaration

```objectivec
- (void) enumerateAssetsAtIndexes:(NSIndexSet *) indexSet options:(NSEnumerationOptions) options usingBlock:(ALAssetsGroupEnumerationResultsBlock) enumerationBlock;
```

## Parameters

- `indexSet`: The indexes of the assets to enumerate.

  The index set must not specify any indexes exceeding [numberOfAssets](numberofassets.md).
- `options`: Options for the enumeration.
- `enumerationBlock`: The block to invoke using each of the assets in the group at the indexes in `indexSet`.

<a id="Discussion"></a>

## Discussion

## See Also

### Enumerating assets

- [enumerateAssetsUsingBlock:](enumerateassetsusingblock_.md): Deprecated. Invokes a given block using each of the assets in the group.
- [enumerateAssetsWithOptions:usingBlock:](enumerateassetswithoptions_usingblock_.md): Deprecated. Invokes a given block using each of the assets in the group.
