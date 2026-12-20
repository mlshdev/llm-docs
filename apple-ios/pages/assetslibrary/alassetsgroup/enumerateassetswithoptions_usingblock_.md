> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetsgroup/enumerateassetswithoptions:usingblock:

# enumerateAssetsWithOptions:usingBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Invokes a given block using each of the assets in the group.

## Declaration

```objectivec
- (void) enumerateAssetsWithOptions:(NSEnumerationOptions) options usingBlock:(ALAssetsGroupEnumerationResultsBlock) enumerationBlock;
```

## Parameters

- `options`: Options for the enumeration.
- `enumerationBlock`: The block to invoke using each of the assets in the group.

<a id="Discussion"></a>

## Discussion

## See Also

### Enumerating assets

- [enumerateAssetsUsingBlock:](enumerateassetsusingblock_.md): Deprecated. Invokes a given block using each of the assets in the group.
- [enumerateAssetsAtIndexes:options:usingBlock:](enumerateassetsatindexes_options_usingblock_.md): Deprecated. Invokes a given block using each of the assets in the group at specified indexes.
