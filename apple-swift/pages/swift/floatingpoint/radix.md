> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/radix

# radix

**Framework:** Swift  
**Kind:** Type Property  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

The radix, or base of exponentiation, for a floating-point type.

## Declaration

```swift
static var radix: Int { get }
```

<a id="discussion"></a>

## Discussion

The magnitude of a floating-point value `x` of type `F` can be calculated by using the following formula, where `**` is exponentiation:

```swift
x.significand * (F.radix ** x.exponent)
```

A conforming type may use any integer radix, but values other than 2 (for binary floating-point types) or 10 (for decimal floating-point types) are extraordinarily rare in practice.

## Default Implementations

### FloatingPoint Implementations

- [radix](radix-322z3.md): The radix, or base of exponentiation, for a floating-point type.

## See Also

### Accessing numeric constants

- [infinity](infinity.md): Positive infinity.
- [nan](nan.md): A quiet NaN (“not a number”).
- [pi](pi.md): The mathematical constant pi (π), approximately equal to 3.14159.
- [signalingNaN](signalingnan.md): A signaling NaN (“not a number”).
- [ulpOfOne](ulpofone.md): The unit in the last place of 1.0.
