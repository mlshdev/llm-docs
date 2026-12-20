> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/array/init(_:)-2ln1a

# init(\_:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 15.0+ · iPadOS 15.0+ · Mac Catalyst 15.0+ · macOS 10.14+ · tvOS 16.0+ · visionOS 1.0+

Constructs an Array with the elements of a DataColumn.

## Declaration

```swift
init(_ column: MLDataColumn<Element>)
```

## See Also

### Converting Between Arrays and Create ML Types

- [init(\_:)](init%28__%29-86ka8.md): Conforms when `Element` is `MLDataValue`. Constructs an Array with the elements of an MLUntypedColumn.
- [init(from:)](init%28from_%29.md): Conforms when `Element` conforms to `Decodable`. Creates a new array by decoding from the given decoder.
