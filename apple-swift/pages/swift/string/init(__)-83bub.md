> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/string/init(_:)-83bub

# init(\_:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Creates a String having the given content.

## Declaration

```swift
init?(_ codeUnits: Substring.UTF8View)
```

<a id="discussion"></a>

## Discussion

If `codeUnits` is an ill-formed code unit sequence, the result is `nil`.

> **Complexity**

> O(N), where N is the length of the resulting `String`’s UTF-8 representation.

## See Also

### Working with String Views

- [unicodeScalars](unicodescalars.md): The string’s value represented as a collection of Unicode scalar values.
- [String.UnicodeScalarIndex](unicodescalarindex.md): The index type for a string’s `unicodeScalars` view.
- [init(\_:)](init%28__%29-2t931.md): Creates a string corresponding to the given collection of Unicode scalars.
- [init(\_:)](init%28__%29-11jx3.md): Creates a String having the given content.
- [utf16](utf16.md): A UTF-16 encoding of `self`.
- [init(\_:)](init%28__%29-wbcx.md): Creates a string corresponding to the given sequence of UTF-16 code units.
- [init(\_:)](init%28__%29-expd.md): Creates a String having the given content.
- [utf8](utf8.md): A UTF-8 encoding of `self`.
- [init(\_:)](init%28__%29-6sprj.md): Creates a string corresponding to the given sequence of UTF-8 code units.
