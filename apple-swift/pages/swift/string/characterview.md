> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/string/characterview

# String.CharacterView

**Framework:** Swift  
**Kind:** Type Alias  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

A view of a string’s contents as a collection of characters.

## Declaration

```swift
typealias CharacterView = String
```

<a id="discussion"></a>

## Discussion

Previous versions of Swift provided this view since String itself was not a collection. String is now a collection of characters, so this type is now just an alias for String.

## See Also

### Related String Types

- [Substring](../substring.md): A slice of a string.
- [StringProtocol](../stringprotocol.md): A type that can represent a string as a collection of characters.
- [String.Index](index.md): A position of a character or code unit in a string.
- [String.UnicodeScalarView](unicodescalarview.md): A view of a string’s contents as a collection of Unicode scalar values.
- [String.UTF16View](utf16view.md): A view of a string’s contents as a collection of UTF-16 code units.
- [String.UTF8View](utf8view.md): A view of a string’s contents as a collection of UTF-8 code units.
- [String.Iterator](iterator.md): A type that provides the collection’s iteration interface and encapsulates its iteration state.
- [String.Output](output.md)
- [String.Encoding](encoding.md)
