> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/sign

# sign

**Framework:** Swift  
**Kind:** Instance Property  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

The sign of the floating-point value.

## Declaration

```swift
var sign: FloatingPointSign { get }
```

<a id="discussion"></a>

## Discussion

The `sign` property is `.minus` if the value’s signbit is set, and `.plus` otherwise. For example:

```swift
let x = -33.375
// x.sign == .minus
```

Don’t use this property to check whether a floating point value is negative. For a value `x`, the comparison `x.sign == .minus` is not necessarily the same as `x < 0`. In particular, `x.sign == .minus` if `x` is -0, and while `x < 0` is always `false` if `x` is NaN, `x.sign` could be either `.plus` or `.minus`.

## See Also

### Querying a floating point value

- [significand](significand.md): The significand of the floating-point value.
- [exponent](exponent-swift.property.md): The exponent of the floating-point value.
- [Exponent](exponent-swift.associatedtype.md): A type that can represent any written exponent.
- [floatingPointClass](floatingpointclass.md): The classification of this value.
- [FloatingPointClassification](../floatingpointclassification.md): The IEEE 754 floating-point classes.
- [ulp](ulp.md): The unit in the last place of this value.
- [nextDown](nextdown.md): The greatest representable value that compares less than this value.
- [nextUp](nextup.md): The least representable value that compares greater than this value.
