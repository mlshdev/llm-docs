> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/mutablecollection/subscript(_:)-31dgt

# subscript(\_:)

**Framework:** Swift  
**Kind:** Instance Subscript  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Accesses a contiguous subrange of the collection’s elements.

## Declaration

```swift
override subscript(bounds: Range<Self.Index>) -> Self.SubSequence { get set }
```

## Parameters

- `bounds`: A range of the collection’s indices. The bounds of the range must be valid indices of the collection.

<a id="overview"></a>

## Overview

The accessed slice uses the same indices for the same elements as the original collection. Always use the slice’s `startIndex` property instead of assuming that its indices start at a particular value.

This example demonstrates getting a slice of an array of strings, finding the index of one of the strings in the slice, and then using that index in the original array.

```swift
var streets = ["Adams", "Bryant", "Channing", "Douglas", "Evarts"]
let streetsSlice = streets[2 ..< streets.endIndex]
print(streetsSlice)
// Prints "["Channing", "Douglas", "Evarts"]"

let index = streetsSlice.firstIndex(of: "Evarts")    // 4
streets[index!] = "Eustace"
print(streets[index!])
// Prints "Eustace"
```

> **Complexity**

> O(1)

## Default Implementations

### CxxMutableRandomAccessCollection Implementations

- [subscript(\_:)](https://developer.apple.com/documentation/cxx/cxxmutablerandomaccesscollection/subscript%28_:%29): A C++ implementation of the subscript might be more performant. This overload should only be used if the C++ type does not define `operator[]`.

### MutableCollection Implementations

- [subscript(\_:)](subscript%28__%29-1wd4v.md)
- [subscript(\_:)](subscript%28__%29-2qem1.md): Conforms when `SubSequence` is `Slice<Self>`. Accesses a contiguous subrange of the collection’s elements.
- [subscript(\_:)](subscript%28__%29-37d4d.md)
