> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/string/iterator

# String.Iterator

**Framework:** Swift  
**Kind:** Structure  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

A type that provides the collection’s iteration interface and encapsulates its iteration state.

## Declaration

```swift
@frozen struct Iterator
```

<a id="overview"></a>

## Overview

By default, a collection conforms to the `Sequence` protocol by supplying `IndexingIterator` as its associated `Iterator` type.

## Topics

### Instance Methods

- [next()](iterator/next%28%29.md): Advances to the next element and returns it, or `nil` if no next element exists.

### Type Aliases

- [String.Iterator.Element](iterator/element.md): The type of element traversed by the iterator.

## Relationships

### Conforms To

- [IteratorProtocol](../iteratorprotocol.md)
- [Sendable](../sendable.md)
- [SendableMetatype](../sendablemetatype.md)

## See Also

### Related String Types

- [Substring](../substring.md): A slice of a string.
- [StringProtocol](../stringprotocol.md): A type that can represent a string as a collection of characters.
- [String.Index](index.md): A position of a character or code unit in a string.
- [String.CharacterView](characterview.md): A view of a string’s contents as a collection of characters.
- [String.UnicodeScalarView](unicodescalarview.md): A view of a string’s contents as a collection of Unicode scalar values.
- [String.UTF16View](utf16view.md): A view of a string’s contents as a collection of UTF-16 code units.
- [String.UTF8View](utf8view.md): A view of a string’s contents as a collection of UTF-8 code units.
- [String.Output](output.md)
- [String.Encoding](encoding.md)
