> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/string/indexdistance

# String.IndexDistance

**Framework:** Swift  
**Kind:** Type Alias  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

A type that represents the number of steps between two `String.Index` values, where one value is reachable from the other.

> All index distances are now of type Int

## Declaration

```swift
typealias IndexDistance = Int
```

<a id="discussion"></a>

## Discussion

In Swift, *reachability* refers to the ability to produce one value from the other through zero or more applications of `index(after:)`.

## See Also

### Infrequently Used Functionality

- [index(of:)](index%28of_%29.md): Deprecated. Conforms when `Element` conforms to `Equatable`. Returns the first index where the specified value appears in the collection.
- [init(\_:)](init%28__%29-5a5lw.md)
- [init(stringInterpolation:)](init%28stringinterpolation_%29.md): Creates a new instance from an interpolated string literal.
- [init(stringLiteral:)](init%28stringliteral_%29.md): Creates an instance initialized to the given string value.
- [init(unicodeScalarLiteral:)](init%28unicodescalarliteral_%29.md): Conforms when `ExtendedGraphemeClusterLiteralType` is `Self.UnicodeScalarLiteralType`.
- [init(extendedGraphemeClusterLiteral:)](init%28extendedgraphemeclusterliteral_%29.md): Conforms when `ExtendedGraphemeClusterLiteralType` is `Self.StringLiteralType`.
- [customPlaygroundQuickLook](customplaygroundquicklook.md): Deprecated. A custom playground Quick Look for the `String` instance.
- [withContiguousStorageIfAvailable(\_:)](withcontiguousstorageifavailable%28__%29.md): Executes a closure on the sequence’s contiguous storage.
- [init(cString:)](init%28cstring_%29-1gatt.md): Deprecated.
- [init(cString:)](init%28cstring_%29-295hy.md): Deprecated.
- [init(cString:)](init%28cstring_%29-cgw2.md): Deprecated.
- [init(decodingCString:as:)](init%28decodingcstring_as_%29-2zmjc.md): Deprecated.
- [init(decodingCString:as:)](init%28decodingcstring_as_%29-534rp.md): Deprecated.
- [init(validatingCString:)](init%28validatingcstring_%29-1x5p0.md): Deprecated.
- [init(validatingCString:)](init%28validatingcstring_%29-7gjlg.md): Deprecated.
