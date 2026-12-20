> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/floatingpoint/ulpofone

# ulpOfOne

**Framework:** Swift  
**Kind:** Type Property  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

The unit in the last place of 1.0.

## Declaration

```swift
static var ulpOfOne: Self { get }
```

<a id="discussion"></a>

## Discussion

The positive difference between 1.0 and the next greater representable number. `ulpOfOne` corresponds to the value represented by the C macros `FLT_EPSILON`, `DBL_EPSILON`, etc, and is sometimes called *epsilon* or *machine epsilon*. Swift deliberately avoids using the term “epsilon” because:

- Historically “epsilon” has been used to refer to several different concepts in different languages, leading to confusion and bugs.
- The name “epsilon” suggests that this quantity is a good tolerance to choose for approximate comparisons, but it is almost always unsuitable for that purpose.

See also the `ulp` member property.

## Default Implementations

### FloatingPoint Implementations

- [ulpOfOne](ulpofone-3j2pj.md): The unit in the last place of 1.0.

## See Also

### Accessing numeric constants

- [infinity](infinity.md): Positive infinity.
- [nan](nan.md): A quiet NaN (“not a number”).
- [pi](pi.md): The mathematical constant pi (π), approximately equal to 3.14159.
- [radix](radix.md): The radix, or base of exponentiation, for a floating-point type.
- [signalingNaN](signalingnan.md): A signaling NaN (“not a number”).
