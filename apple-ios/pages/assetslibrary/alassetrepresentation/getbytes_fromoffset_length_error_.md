> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetrepresentation/getbytes:fromoffset:length:error:

# getBytes:fromOffset:length:error:

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Instance Method

Copies a specified range of bytes into a given buffer.

## Declaration

```objectivec
- (NSUInteger) getBytes:(uint8_t *) buffer fromOffset:(long long) offset length:(NSUInteger) length error:(NSError **) error;
```

## Parameters

- `buffer`: A buffer into which to copy the data.

  You typically use [size](size.md) to allocate a buffer of the right size.
- `offset`: The number of bytes from the beginning of the file to start copying.
- `length`: The number of bytes to copy.
- `error`: If an error occurs, upon return contains an `NSError` object that describes the problem.

  Pass `NULL` if you do not want error information.

<a id="return-value"></a>

## Return Value

The number of bytes actually written to `buffer`. The number of bytes read will be less than the requested range if the range exceeds the file’s size. If an error occurs, returns `0`.

<a id="Discussion"></a>

## Discussion

This method returns the biggest, best representation available.

> **Note**

>  In iOS 8 and later, use the Photos framework to access different versions and sizes of a photo asset. See [PHImageManager](https://developer.apple.com/documentation/photos/phimagemanager).

## See Also

### Getting raw data

- [size](size.md): Deprecated. Returns the size in bytes of the file for the representation.
