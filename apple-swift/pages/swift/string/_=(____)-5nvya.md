> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/string/_=(_:_:)-5nvya

# \>=(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns a Boolean value indicating whether the value of the first argument is greater than or equal to that of the second argument.

## Declaration

```swift
static func >= (lhs: borrowing Self, rhs: borrowing Self) -> Bool
```

## Parameters

- `lhs`: A value to compare.
- `rhs`: Another value to compare.

<a id="return-value"></a>

## Return Value

`true` if `lhs` is greater than or equal to `rhs`; otherwise, `false`.

<a id="discussion"></a>

## Discussion

This is the default implementation of the greater-than-or-equal-to operator (`>=`) for any type that conforms to `Comparable`.

## See Also

### Comparing Strings Using Operators

- [==(\_:\_:)](==%28____%29.md): Returns a Boolean value indicating whether two values are equal.
- [==(\_:\_:)](==%28____%29-8kzxf.md)
- [!=(\_:\_:)](!=%28____%29-9vqnx.md): Returns a Boolean value indicating whether two values are not equal.
- [!=(\_:\_:)](!=%28____%29-frzf.md)
- [\<(\_:\_:)](_%28____%29.md): Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.
- [\<(\_:\_:)](_%28____%29-8d1wy.md)
- [\<=(\_:\_:)](_=%28____%29-5i1qy.md): Returns a Boolean value indicating whether the value of the first argument is less than or equal to that of the second argument.
- [\<=(\_:\_:)](_=%28____%29-5y22v.md)
- [\>(\_:\_:)](_%28____%29-3izr3.md): Returns a Boolean value indicating whether the value of the first argument is greater than that of the second argument.
- [\>(\_:\_:)](_%28____%29-6o7qv.md)
- [\>=(\_:\_:)](_=%28____%29-nd86.md)
- [~=(\_:\_:)](~=%28____%29.md)
