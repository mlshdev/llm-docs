> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/autoreleasingunsafemutablepointer/!=(_:_:)-48qvt

# !=(\_:\_:)

**Framework:** Swift  
**Kind:** Operator  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns a Boolean value indicating whether two pointers represent different memory addresses.

## Declaration

```swift
static func != <Other>(lhs: Self, rhs: Other) -> Bool where Other : _Pointer
```

## Parameters

- `lhs`: A pointer.
- `rhs`: Another pointer.

<a id="return-value"></a>

## Return Value

`true` if `lhs` and `rhs` reference different memory addresses; otherwise, `false`.

## See Also

### Comparing Pointers

- [==(\_:\_:)](==%28____%29-4wfti.md): Returns a Boolean value indicating whether two values are equal.
- [!=(\_:\_:)](!=%28____%29-9vqnj.md): Returns a Boolean value indicating whether two values are not equal.
