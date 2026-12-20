> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/array/init(repeating:count:)

# init(repeating:count:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Creates a new array containing the specified number of a single, repeated value.

## Declaration

```swift
init(repeating repeatedValue: Element, count: Int)
```

## Parameters

- `repeatedValue`: The element to repeat.
- `count`: The number of times to repeat the value passed in the `repeating` parameter. `count` must be zero or greater.

<a id="discussion"></a>

## Discussion

Here’s an example of creating an array initialized with five strings containing the letter *Z*.

```swift
let fiveZs = Array(repeating: "Z", count: 5)
print(fiveZs)
// Prints "["Z", "Z", "Z", "Z", "Z"]"
```

## See Also

### Creating an Array

- [init()](init%28%29.md): Creates a new, empty array.
- [init(\_:)](init%28__%29-1ip9h.md): Creates a new instance of a collection containing the elements of a sequence.
- [init(\_:)](init%28__%29-236cl.md): Creates an array containing the elements of a sequence.
- [init(capacity:initializingWith:)](init%28capacity_initializingwith_%29.md): Creates an array with the specified capacity, and then calls the given closure with an output span covering the array’s uninitialized memory.
- [init(unsafeUninitializedCapacity:initializingWith:)](init%28unsafeuninitializedcapacity_initializingwith_%29.md): Creates an array with the specified capacity, and then calls the given closure with a buffer covering the array’s uninitialized memory.
