> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/dictionary/reservecapacity(_:)

# reserveCapacity(\_:)

**Framework:** Swift  
**Kind:** Instance Method  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Reserves enough space to store the specified number of key-value pairs.

## Declaration

```swift
mutating func reserveCapacity(_ minimumCapacity: Int)
```

## Parameters

- `minimumCapacity`: The requested number of key-value pairs to store.

<a id="discussion"></a>

## Discussion

If you are adding a known number of key-value pairs to a dictionary, use this method to avoid multiple reallocations. This method ensures that the dictionary has unique, mutable, contiguous storage, with space allocated for at least the requested number of key-value pairs.

Calling the `reserveCapacity(_:)` method on a dictionary with bridged storage triggers a copy to contiguous storage even if the existing storage has room to store `minimumCapacity` key-value pairs.

## See Also

### Adding Keys and Values

- [updateValue(\_:forKey:)](updatevalue%28__forkey_%29.md): Conforms when `Key` conforms to `Hashable`. Updates the value stored in the dictionary for the given key, or adds a new key-value pair if the key does not exist.
- [merge(\_:uniquingKeysWith:)](merge%28__uniquingkeyswith_%29-84ffe.md): Conforms when `Key` conforms to `Hashable`. Merges the key-value pairs in the given sequence into the dictionary, using a combining closure to determine the value for any duplicate keys.
- [merge(\_:uniquingKeysWith:)](merge%28__uniquingkeyswith_%29-1u8be.md): Conforms when `Key` conforms to `Hashable`. Merges the given dictionary into this dictionary, using a combining closure to determine the value for any duplicate keys.
- [merging(\_:uniquingKeysWith:)](merging%28__uniquingkeyswith_%29-6cztu.md): Conforms when `Key` conforms to `Hashable`. Creates a dictionary by merging key-value pairs in a sequence into the dictionary, using a combining closure to determine the value for duplicate keys.
- [merging(\_:uniquingKeysWith:)](merging%28__uniquingkeyswith_%29-4vrqz.md): Conforms when `Key` conforms to `Hashable`. Creates a dictionary by merging the given dictionary into this dictionary, using a combining closure to determine the value for duplicate keys.
