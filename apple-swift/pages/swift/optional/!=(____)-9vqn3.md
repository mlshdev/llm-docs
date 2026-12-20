> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/optional/!=(_:_:)-9vqn3

# !=(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns a Boolean value indicating whether two values are not equal.

## Declaration

```swift
static func != (lhs: borrowing Self, rhs: borrowing Self) -> Bool
```

## Parameters

- `lhs`: A value to compare.
- `rhs`: Another value to compare.

<a id="discussion"></a>

## Discussion

Inequality is the inverse of equality. For any values `a` and `b`, `a != b` implies that `a == b` is `false`.

This is the default implementation of the not-equal-to operator (`!=`) for any type that conforms to `Equatable`.

## See Also

### Comparing Optional Values

- [==(\_:\_:)](==%28____%29-m6x.md): Conforms when `Wrapped` conforms to `Equatable`. Returns a Boolean value indicating whether two optional instances are equal.
- [==(\_:\_:)](==%28____%29-1j2c8.md): Returns a Boolean value indicating whether the right-hand-side argument is `nil`.
- [==(\_:\_:)](==%28____%29-2tyup.md): Returns a Boolean value indicating whether the left-hand-side argument is `nil`.
- [!=(\_:\_:)](!=%28____%29-6y4t6.md): Returns a Boolean value indicating whether the right-hand-side argument is not `nil`.
- [!=(\_:\_:)](!=%28____%29-9e46a.md): Returns a Boolean value indicating whether the left-hand-side argument is not `nil`.
- [~=(\_:\_:)](~=%28____%29.md): Returns a Boolean value indicating whether an argument matches `nil`.
