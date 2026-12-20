> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/int/_(_:_:)-3wpum

# \<(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.

## Declaration

```swift
static func < (lhs: Int, rhs: Int) -> Bool
```

## Parameters

- `lhs`: A value to compare.
- `rhs`: Another value to compare.

<a id="discussion"></a>

## Discussion

This function is the only requirement of the `Comparable` protocol. The remainder of the relational operator functions are implemented by the standard library for any type that conforms to `Comparable`.

## See Also

### Comparison

- [==(\_:\_:)](==%28____%29.md): Returns a Boolean value indicating whether two values are equal.
- [==(\_:\_:)](==%28____%29-1zalu.md): Returns a Boolean value indicating whether the two given values are equal.
- [!=(\_:\_:)](!=%28____%29.md)
- [!=(\_:\_:)](!=%28____%29-4jphg.md): Returns a Boolean value indicating whether the two given values are not equal.
- [\<(\_:\_:)](_%28____%29-3r70c.md): Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.
- [\<=(\_:\_:)](_=%28____%29-28qlv.md): Returns a Boolean value indicating whether the value of the first argument is less than or equal to that of the second argument.
- [\<=(\_:\_:)](_=%28____%29-yera.md): Returns a Boolean value indicating whether the value of the first argument is less than or equal to that of the second argument.
- [\>(\_:\_:)](_%28____%29-9cdiy.md): Returns a Boolean value indicating whether the value of the first argument is greater than that of the second argument.
- [\>(\_:\_:)](_%28____%29-7d57p.md): Returns a Boolean value indicating whether the value of the first argument is greater than that of the second argument.
- [\>=(\_:\_:)](_=%28____%29-443dp.md): Returns a Boolean value indicating whether the value of the first argument is greater than or equal to that of the second argument.
- [\>=(\_:\_:)](_=%28____%29-7v58y.md): Returns a Boolean value indicating whether the value of the first argument is greater than or equal to that of the second argument.
