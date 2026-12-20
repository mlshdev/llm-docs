> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/init(signof:magnitudeof:)

# init(signOf:magnitudeOf:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Creates a new floating-point value using the sign of one value and the magnitude of another.

## Declaration

```swift
init(signOf: Self, magnitudeOf: Self)
```

## Parameters

- `signOf`: A value from which to use the sign. The result of the initializer has the same sign as `signOf`.
- `magnitudeOf`: A value from which to use the magnitude. The result of the initializer has the same magnitude as `magnitudeOf`.

<a id="discussion"></a>

## Discussion

The following example uses this initializer to create a new `Double` instance with the sign of `a` and the magnitude of `b`:

```swift
let a = -21.5
let b = 305.15
let c = Double(signOf: a, magnitudeOf: b)
print(c)
// Prints "-305.15"
```

This initializer implements the IEEE 754 `copysign` operation.

## Default Implementations

### FloatingPoint Implementations

- [init(signOf:magnitudeOf:)](init%28signof_magnitudeof_%29-9n676.md): Creates a new floating-point value using the sign of one value and the magnitude of another.

## See Also

### Creating a floating point value

- [init(\_:)](init%28__%29-2f8bx.md): Creates a new value, rounded to the closest possible representation.
- [init(\_:)](init%28__%29-2xwlo.md): Creates a new value, rounded to the closest possible representation.
- [init(exactly:)](init%28exactly_%29.md): Creates a new value, if the given integer can be represented exactly.
- [init(sign:exponent:significand:)](init%28sign_exponent_significand_%29.md): Creates a new value from the given sign, exponent, and significand.
