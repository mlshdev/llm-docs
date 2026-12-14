> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrary/enumerategroupswithtypes:usingblock:failureblock:

# enumerateGroupsWithTypes:usingBlock:failureBlock:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Invokes a given block passing as a parameter each of the asset groups that match the given asset group type.

## Declaration

```objectivec
- (void) enumerateGroupsWithTypes:(ALAssetsGroupType) types usingBlock:(ALAssetsLibraryGroupsEnumerationResultsBlock) enumerationBlock failureBlock:(ALAssetsLibraryAccessFailureBlock) failureBlock;
```

## Parameters

- `types`: The types of asset group over which to enumerate.

  The value is a bitfield; you can OR together values from [ALAssetsGroupType](../alassetsgrouptype.md).
- `enumerationBlock`: The block to invoke using each asset group in turn.

  When the enumeration is done, `enumerationBlock` is invoked with `group` set to `nil`.

  For a description of the block, see [ALAssetsLibraryGroupsEnumerationResultsBlock](../alassetslibrarygroupsenumerationresultsblock.md).
- `failureBlock`: The block to invoke if the user denies access to the assets library.

  For a description of the block, see [ALAssetsLibraryAccessFailureBlock](../alassetslibraryaccessfailureblock.md).

<a id="Discussion"></a>

## Discussion

The results are passed one by one to the caller by executing the enumeration block.

This method is asynchronous. When groups are enumerated, the user may be asked to confirm the application’s access to the data; the method, though, returns immediately. You should perform whatever work you want with the assets in `enumerationBlock`.

If the user denies access to the application, or if no application is allowed to access the data, the `failureBlock` is called.

<a id="Special-considerations"></a>

### Special considerations

This method will fail with error [ALAssetsLibraryAccessGloballyDeniedError](../alassetslibraryaccessgloballydeniederror.md) if the user has not enabled Location Services (in Settings \> General).
