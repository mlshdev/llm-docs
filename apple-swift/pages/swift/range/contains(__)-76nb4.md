> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/range/contains(_:)-76nb4

# contains(\_:)

**Framework:** Swift  
**Kind:** Instance Method  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

Returns a Boolean value indicating whether the given element is contained within the range.

## Declaration

```swift
func contains(_ element: Bound) -> Bool
```

## Parameters

- `element`: The element to check for containment.

<a id="return-value"></a>

## Return Value

`true` if `element` is contained in the range; otherwise, `false`.

<a id="discussion"></a>

## Discussion

Because `Range` represents a half-open range, a `Range` instance does not contain its upper bound. `element` is contained in the range if it is greater than or equal to the lower bound and less than the upper bound.

## See Also

### Checking for Containment

- [contains(\_:)](contains%28__%29-680jp.md): Conforms when `Bound` conforms to `Comparable`. Returns a Boolean value indicating whether the given closed range is contained within this range.
- [contains(\_:)](contains%28__%29-4xxju.md): Conforms when `Bound` conforms to `Comparable`. Returns a Boolean value indicating whether the given range is contained within this range.
- [~=(\_:\_:)](~=%28____%29.md): Returns a Boolean value indicating whether a value is included in a range.
