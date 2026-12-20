> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/comparable/_(_:_:)-9jp4d

# \<(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.

## Declaration

```swift
static func < (lhs: borrowing Self, rhs: borrowing Self) -> Bool
```

## Parameters

- `lhs`: A value to compare.
- `rhs`: Another value to compare.

<a id="discussion"></a>

## Discussion

This function is the only requirement of the `Comparable` protocol. The remainder of the relational operator functions are implemented by the standard library for any type that conforms to `Comparable`.

## Default Implementations

### Comparable Implementations

- [\<(\_:\_:)](_%28____%29-2qz41.md): Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.
- [\<(\_:\_:)](_%28____%29-8kchc.md): Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.
- [\<(\_:\_:)](_%28____%29-8ogs5.md)
- [\<(\_:\_:)](_%28____%29-z2os.md): Returns a Boolean value indicating whether the value of the first argument is less than that of the second argument.

## See Also

### Comparable Requirements

- [\<=(\_:\_:)](_=%28____%29-buc5.md): Returns a Boolean value indicating whether the value of the first argument is less than or equal to that of the second argument.
- [\>(\_:\_:)](_%28____%29-8j02g.md): Returns a Boolean value indicating whether the value of the first argument is greater than that of the second argument.
- [\>=(\_:\_:)](_=%28____%29-4hu01.md): Returns a Boolean value indicating whether the value of the first argument is greater than or equal to that of the second argument.
