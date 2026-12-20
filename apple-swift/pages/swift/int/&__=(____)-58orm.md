> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/int/&__=(_:_:)-58orm

# &\<\<=(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns the result of shifting a value’s binary representation the specified number of digits to the left, masking the shift amount to the type’s bit width, and stores the result in the left-hand-side variable.

## Declaration

```swift
static func &<<= (lhs: inout Int, rhs: Int)
```

## Parameters

- `lhs`: The value to shift.
- `rhs`: The number of bits to shift `lhs` to the left. If `rhs` is outside the range `0..<lhs.bitWidth`, it is masked to produce a value within that range.

<a id="discussion"></a>

## Discussion

The `&<<=` operator performs a *masking shift*, where the value used as `rhs` is masked to produce a value in the range `0..<lhs.bitWidth`. The shift is performed using this masked value.

The following example defines `x` as an instance of `UInt8`, an 8-bit, unsigned integer type. If you use `2` as the right-hand-side value in an operation on `x`, the shift amount requires no masking.

```swift
var x: UInt8 = 30                 // 0b00011110
x &<<= 2
// x == 120                       // 0b01111000
```

However, if you pass `19` as `rhs`, the method first bitmasks `rhs` to `3`, and then uses that masked value as the number of bits to shift `lhs`.

```swift
var y: UInt8 = 30                 // 0b00011110
y &<<= 19
// y == 240                       // 0b11110000
```

## See Also

### Bit Shift

- [\<\<(\_:\_:)](__%28____%29-60q97.md): Returns the result of shifting a value’s binary representation the specified number of digits to the left.
- [\<\<(\_:\_:)](__%28____%29-2xfjq.md): Returns the result of shifting a value’s binary representation the specified number of digits to the left.
- [\<\<=(\_:\_:)](__=%28____%29-66xgb.md): Stores the result of shifting a value’s binary representation the specified number of digits to the left in the left-hand-side variable.
- [\>\>(\_:\_:)](__%28____%29-635pg.md): Returns the result of shifting a value’s binary representation the specified number of digits to the right.
- [\>\>(\_:\_:)](__%28____%29-97tkh.md): Returns the result of shifting a value’s binary representation the specified number of digits to the right.
- [\>\>=(\_:\_:)](__=%28____%29-9p0ct.md): Stores the result of shifting a value’s binary representation the specified number of digits to the right in the left-hand-side variable.
- [&\<\<(\_:\_:)](&__%28____%29-3euzz.md): Returns the result of shifting a value’s binary representation the specified number of digits to the left, masking the shift amount to the type’s bit width.
- [&\<\<(\_:\_:)](&__%28____%29-voti.md): Returns the result of shifting a value’s binary representation the specified number of digits to the left, masking the shift amount to the type’s bit width.
- [&\<\<=(\_:\_:)](&__=%28____%29-13miv.md): Returns the result of shifting a value’s binary representation the specified number of digits to the left, masking the shift amount to the type’s bit width, and stores the result in the left-hand-side variable.
- [&\>\>(\_:\_:)](&__%28____%29-35o0c.md): Returns the result of shifting a value’s binary representation the specified number of digits to the right, masking the shift amount to the type’s bit width.
- [&\>\>(\_:\_:)](&__%28____%29-76ndv.md): Returns the result of shifting a value’s binary representation the specified number of digits to the right, masking the shift amount to the type’s bit width.
- [&\>\>=(\_:\_:)](&__=%28____%29-2i06i.md): Calculates the result of shifting a value’s binary representation the specified number of digits to the right, masking the shift amount to the type’s bit width, and stores the result in the left-hand-side variable.
- [&\>\>=(\_:\_:)](&__=%28____%29-704vj.md): Calculates the result of shifting a value’s binary representation the specified number of digits to the right, masking the shift amount to the type’s bit width, and stores the result in the left-hand-side variable.
