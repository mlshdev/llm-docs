> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/signalingnan

# signalingNaN

**Framework:** Swift  
**Kind:** Type Property  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

A signaling NaN (“not a number”).

## Declaration

```swift
static var signalingNaN: Self { get }
```

<a id="discussion"></a>

## Discussion

The default IEEE 754 behavior of operations involving a signaling NaN is to raise the Invalid flag in the floating-point environment and return a quiet NaN.

Operations on types conforming to the `FloatingPoint` protocol should support this behavior, but they might also support other options. For example, it would be reasonable to implement alternative operations in which operating on a signaling NaN triggers a runtime error or results in a diagnostic for debugging purposes. Types that implement alternative behaviors for a signaling NaN must document the departure.

Other than these signaling operations, a signaling NaN behaves in the same manner as a quiet NaN.

## See Also

### Accessing numeric constants

- [infinity](infinity.md): Positive infinity.
- [nan](nan.md): A quiet NaN (“not a number”).
- [pi](pi.md): The mathematical constant pi (π), approximately equal to 3.14159.
- [radix](radix.md): The radix, or base of exponentiation, for a floating-point type.
- [ulpOfOne](ulpofone.md): The unit in the last place of 1.0.
