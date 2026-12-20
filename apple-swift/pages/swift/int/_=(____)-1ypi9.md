> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/int/_=(_:_:)-1ypi9

# ^=(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Stores the result of performing a bitwise XOR operation on the two given values in the left-hand-side variable.

## Declaration

```swift
static func ^= (lhs: inout Int, rhs: Int)
```

## Parameters

- `lhs`: An integer value.
- `rhs`: Another integer value.

<a id="discussion"></a>

## Discussion

A bitwise XOR operation, also known as an exclusive OR operation, results in a value that has each bit set to `1` where *one or the other but not both* of its arguments had that bit set to `1`. For example:

```swift
var x: UInt8 = 5          // 0b00000101
let y: UInt8 = 14         // 0b00001110
x ^= y                    // 0b00001011
```

## See Also

### Bitwise Operations

- [&(\_:\_:)](&%28____%29.md): Returns the result of performing a bitwise AND operation on the two given values.
- [&=(\_:\_:)](&=%28____%29.md): Stores the result of performing a bitwise AND operation on the two given values in the left-hand-side variable.
- [|(\_:\_:)](_%28____%29-26x3w.md): Returns the result of performing a bitwise OR operation on the two given values.
- [|=(\_:\_:)](_=%28____%29-4b29i.md): Stores the result of performing a bitwise OR operation on the two given values in the left-hand-side variable.
- [^(\_:\_:)](_%28____%29-591r5.md): Returns the result of performing a bitwise XOR operation on the two given values.
- [~(\_:)](~%28__%29.md): Returns the inverse of the bits set in the argument.
