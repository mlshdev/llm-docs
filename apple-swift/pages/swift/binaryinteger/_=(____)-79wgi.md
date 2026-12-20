> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/binaryinteger/_=(_:_:)-79wgi

# %=(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Divides the first value by the second and stores the remainder in the left-hand-side variable.

## Declaration

```swift
static func %= (lhs: inout Self, rhs: Self)
```

## Parameters

- `lhs`: The value to divide.
- `rhs`: The value to divide `lhs` by. `rhs` must not be zero.

<a id="discussion"></a>

## Discussion

The result has the same sign as `lhs` and has a magnitude less than `rhs.magnitude`.

```swift
var x = 22
x %= 5
// x == 2

var y = 22
y %= -5
// y == 2

var z = -22
z %= -5
// z == -2
```

## See Also

### Arithmetic with Assignment

- [+=(\_:\_:)](+=%28____%29.md): Adds two values and stores the result in the left-hand-side variable.
- [-=(\_:\_:)](-=%28____%29.md): Subtracts the second value from the first and stores the difference in the left-hand-side variable.
- [\*=(\_:\_:)](_=%28____%29.md): Multiplies two values and stores the result in the left-hand-side variable.
- [/=(\_:\_:)](_=%28____%29-20xv1.md): Divides the first value by the second and stores the quotient in the left-hand-side variable.
