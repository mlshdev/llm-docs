> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/binaryinteger/_(_:_:)-6qhsw

# |(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns the result of performing a bitwise OR operation on the two given values.

## Declaration

```swift
static func | (lhs: Self, rhs: Self) -> Self
```

## Parameters

- `lhs`: An integer value.
- `rhs`: Another integer value.

<a id="discussion"></a>

## Discussion

A bitwise OR operation results in a value that has each bit set to `1` where *one or both* of its arguments have that bit set to `1`. For example:

```swift
let x: UInt8 = 5          // 0b00000101
let y: UInt8 = 14         // 0b00001110
let z = x | y             // 0b00001111
// z == 15
```

## Default Implementations

### BinaryInteger Implementations

- [|(\_:\_:)](_%28____%29-3hhq.md): Returns the result of performing a bitwise OR operation on the two given values.

## See Also

### Bitwise Operations

- [&(\_:\_:)](&%28____%29.md): Returns the result of performing a bitwise AND operation on the two given values.
- [&=(\_:\_:)](&=%28____%29.md): Stores the result of performing a bitwise AND operation on the two given values in the left-hand-side variable.
- [|=(\_:\_:)](_=%28____%29-4vfmj.md): Stores the result of performing a bitwise OR operation on the two given values in the left-hand-side variable.
- [^(\_:\_:)](_%28____%29-3qw5d.md): Returns the result of performing a bitwise XOR operation on the two given values.
- [^=(\_:\_:)](_=%28____%29-1fatv.md): Stores the result of performing a bitwise XOR operation on the two given values in the left-hand-side variable.
- [~(\_:)](~%28__%29.md): Returns the inverse of the bits set in the argument.
