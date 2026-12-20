> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/bidirectionalcollection/subscript(_:)-5tj5

# subscript(\_:)

**Framework:** Swift  
**Kind:** Instance Subscript  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Accesses the element at the specified position.

## Declaration

```swift
override subscript(position: Self.Index) -> Self.Element { get }
```

## Parameters

- `position`: The position of the element to access. `position` must be a valid index of the collection that is not equal to the `endIndex` property.

<a id="overview"></a>

## Overview

The following example accesses an element of an array through its subscript to print its value:

```swift
var streets = ["Adams", "Bryant", "Channing", "Douglas", "Evarts"]
print(streets[1])
// Prints "Bryant"
```

You can subscript a collection with any valid index other than the collection’s end index. The end index refers to the position one past the last element of a collection, so it doesn’t correspond with an element.

> **Complexity**

> O(1)

## Default Implementations

### CxxMutableRandomAccessCollection Implementations

- [subscript(\_:)](https://developer.apple.com/documentation/cxx/cxxmutablerandomaccesscollection/subscript%28_:%29): A C++ implementation of the subscript might be more performant. This overload should only be used if the C++ type does not define `operator[]`.

### CxxRandomAccessCollection Implementations

- [subscript(\_:)](https://developer.apple.com/documentation/cxx/cxxrandomaccesscollection/subscript%28_:%29): A C++ implementation of the subscript might be more performant. This overload should only be used if the C++ type does not define `operator[]`.
