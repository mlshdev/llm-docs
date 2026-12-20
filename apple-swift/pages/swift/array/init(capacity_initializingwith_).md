> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/array/init(capacity:initializingwith:)

# init(capacity:initializingWith:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 12.2+ · iPadOS 12.2+ · Mac Catalyst 12.2+ · macOS 10.14.4+ · tvOS 12.2+ · visionOS 1.0+ · watchOS 5.2+

Creates an array with the specified capacity, and then calls the given closure with an output span covering the array’s uninitialized memory.

## Declaration

```swift
init<E>(capacity: Int, initializingWith initializer: @_lifetime(span: copy span) (inout OutputSpan<Element>) throws(E) -> Void) throws(E) where E : Error
```

## Parameters

- `capacity`: The number of elements to allocate space for in the new array.
- `initializer`: A closure that initializes the elements of the new array.

  - Parameters:

    - span: An `OutputSpan` covering uninitialized memory with space for the specified number of elements.

<a id="discussion"></a>

## Discussion

Inside the closure, initialize elements by appending to the `OutputSpan`. The `OutputSpan` keeps track of memory’s initialization state, ensuring safety. Its `count` at the end of the closure will become the `count` of the newly-initialized array.

> **Note**

> While the resulting array may have a capacity larger than the requested amount, the `OutputSpan` passed to the closure will cover exactly the number of elements requested.

## See Also

### Creating an Array

- [init()](init%28%29.md): Creates a new, empty array.
- [init(\_:)](init%28__%29-1ip9h.md): Creates a new instance of a collection containing the elements of a sequence.
- [init(\_:)](init%28__%29-236cl.md): Creates an array containing the elements of a sequence.
- [init(repeating:count:)](init%28repeating_count_%29.md): Creates a new array containing the specified number of a single, repeated value.
- [init(unsafeUninitializedCapacity:initializingWith:)](init%28unsafeuninitializedcapacity_initializingwith_%29.md): Creates an array with the specified capacity, and then calls the given closure with a buffer covering the array’s uninitialized memory.
