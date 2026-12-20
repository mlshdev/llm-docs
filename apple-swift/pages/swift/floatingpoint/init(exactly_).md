> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/init(exactly:)

# init(exactly:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Creates a new value, if the given integer can be represented exactly.

## Declaration

```swift
init?<Source>(exactly value: Source) where Source : BinaryInteger
```

## Parameters

- `value`: The integer to convert to a floating-point value.

<a id="discussion"></a>

## Discussion

If the given integer cannot be represented exactly, the result is `nil`.

## Default Implementations

### BinaryFloatingPoint Implementations

- [init(exactly:)](../binaryfloatingpoint/init%28exactly_%29-6fobm.md): Creates a new instance from the given value, if it can be represented exactly.
- [init(exactly:)](../binaryfloatingpoint/init%28exactly_%29-9lyid.md): Conforms when `RawSignificand` conforms to `FixedWidthInteger`. Creates a new value, if the given integer can be represented exactly.

## See Also

### Creating a floating point value

- [init(\_:)](init%28__%29-2f8bx.md): Creates a new value, rounded to the closest possible representation.
- [init(\_:)](init%28__%29-2xwlo.md): Creates a new value, rounded to the closest possible representation.
- [init(sign:exponent:significand:)](init%28sign_exponent_significand_%29.md): Creates a new value from the given sign, exponent, and significand.
- [init(signOf:magnitudeOf:)](init%28signof_magnitudeof_%29.md): Creates a new floating-point value using the sign of one value and the magnitude of another.
