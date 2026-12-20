> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/ulp

# ulp

**Framework:** Swift  
**Kind:** Instance Property  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

The unit in the last place of this value.

## Declaration

```swift
var ulp: Self { get }
```

<a id="discussion"></a>

## Discussion

This is the unit of the least significant digit in this value’s significand. For most numbers `x`, this is the difference between `x` and the next greater (in magnitude) representable number. There are some edge cases to be aware of:

- If `x` is not a finite number, then `x.ulp` is NaN.
- If `x` is very small in magnitude, then `x.ulp` may be a subnormal number. If a type does not support subnormals, `x.ulp` may be rounded to zero.
- `greatestFiniteMagnitude.ulp` is a finite number, even though the next greater representable value is `infinity`.

See also the `ulpOfOne` static property.

## See Also

### Querying a floating point value

- [sign](sign.md): The sign of the floating-point value.
- [significand](significand.md): The significand of the floating-point value.
- [exponent](exponent-swift.property.md): The exponent of the floating-point value.
- [Exponent](exponent-swift.associatedtype.md): A type that can represent any written exponent.
- [floatingPointClass](floatingpointclass.md): The classification of this value.
- [FloatingPointClassification](../floatingpointclassification.md): The IEEE 754 floating-point classes.
- [nextDown](nextdown.md): The greatest representable value that compares less than this value.
- [nextUp](nextup.md): The least representable value that compares greater than this value.
