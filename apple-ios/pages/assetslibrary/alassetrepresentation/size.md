> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/size

# size

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Returns the size in bytes of the file for the representation.

## Declaration

```objectivec
- (long long) size;
```

<a id="return-value"></a>

## Return Value

The size  in bytes of the file for the representation.

<a id="Discussion"></a>

## Discussion

You typically use this method to allocate a buffer of the right size for [getBytes:fromOffset:length:error:](getbytes_fromoffset_length_error_.md).

## See Also

### Getting raw data

- [getBytes:fromOffset:length:error:](getbytes_fromoffset_length_error_.md): Deprecated. Copies a specified range of bytes into a given buffer.
