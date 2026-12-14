> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/enumerateassetsusingblock:

# enumerateAssetsUsingBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Invokes a given block using each of the assets in the group.

## Declaration

```objectivec
- (void) enumerateAssetsUsingBlock:(ALAssetsGroupEnumerationResultsBlock) enumerationBlock;
```

## Parameters

- `enumerationBlock`: The block to invoke using each of the assets in the group.

<a id="Discussion"></a>

## Discussion

## See Also

### Enumerating assets

- [enumerateAssetsWithOptions:usingBlock:](enumerateassetswithoptions_usingblock_.md): Deprecated. Invokes a given block using each of the assets in the group.
- [enumerateAssetsAtIndexes:options:usingBlock:](enumerateassetsatindexes_options_usingblock_.md): Deprecated. Invokes a given block using each of the assets in the group at specified indexes.
