> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/sequence/drop(while:)

# drop(while:)

**Framework:** Swift  
**Kind:** Instance Method  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns a sequence by skipping the initial, consecutive elements that satisfy the given predicate.

## Declaration

```swift
func drop(while predicate: (Self.Element) throws -> Bool) rethrows -> DropWhileSequence<Self>
```

## Parameters

- `predicate`: A closure that takes an element of the sequence as its argument and returns a Boolean value indicating whether the element should be included in the result.

<a id="return-value"></a>

## Return Value

A sequence starting after the initial, consecutive elements that satisfy `predicate`.

<a id="discussion"></a>

## Discussion

The following example uses the `drop(while:)` method to skip over the positive numbers at the beginning of the `numbers` array. The result begins with the first element of `numbers` that does not satisfy `predicate`.

```swift
let numbers = [3, 7, 4, -2, 9, -6, 10, 1]
let startingWithNegative = numbers.drop(while: { $0 > 0 })
// startingWithNegative == [-2, 9, -6, 10, 1]
```

If `predicate` matches every element in the sequence, the result is an empty sequence.

> **Complexity**

> O(*k*), where *k* is the number of elements to drop from the beginning of the sequence.

## See Also

### Excluding Elements

- [dropFirst(\_:)](dropfirst%28__%29.md): Returns a sequence containing all but the given number of initial elements.
- [dropLast(\_:)](droplast%28__%29.md): Returns a sequence containing all but the given number of final elements.
- [filter(\_:)](filter%28__%29-8li9y.md)
- [filter(\_:)](filter%28__%29-3gbw.md): Returns an array containing, in order, the elements of the sequence that satisfy the given predicate.
