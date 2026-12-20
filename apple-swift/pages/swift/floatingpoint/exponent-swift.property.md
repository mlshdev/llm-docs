> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/exponent-swift.property

# exponent

**Framework:** Swift  
**Kind:** Instance Property  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

The exponent of the floating-point value.

## Declaration

```swift
var exponent: Self.Exponent { get }
```

<a id="discussion"></a>

## Discussion

The *exponent* of a floating-point value is the integer part of the logarithm of the value’s magnitude. For a value `x` of a floating-point type `F`, the magnitude can be calculated as the following, where `**` is exponentiation:

```swift
x.significand * (F.radix ** x.exponent)
```

In the next example, `y` has a value of `21.5`, which is encoded as `1.34375 * 2 ** 4`. The significand of `y` is therefore 1.34375.

```swift
let y: Double = 21.5
// y.significand == 1.34375
// y.exponent == 4
// Double.radix == 2
```

The `exponent` property has the following edge cases:

- If `x` is zero, then `x.exponent` is `Int.min`.
- If `x` is +/-infinity or NaN, then `x.exponent` is `Int.max`

This property implements the `logB` operation defined by the [IEEE 754 specification](http://ieeexplore.ieee.org/servlet/opac?punumber=4610933).

## See Also

### Querying a floating point value

- [sign](sign.md): The sign of the floating-point value.
- [significand](significand.md): The significand of the floating-point value.
- [Exponent](exponent-swift.associatedtype.md): A type that can represent any written exponent.
- [floatingPointClass](floatingpointclass.md): The classification of this value.
- [FloatingPointClassification](../floatingpointclassification.md): The IEEE 754 floating-point classes.
- [ulp](ulp.md): The unit in the last place of this value.
- [nextDown](nextdown.md): The greatest representable value that compares less than this value.
- [nextUp](nextup.md): The least representable value that compares greater than this value.
