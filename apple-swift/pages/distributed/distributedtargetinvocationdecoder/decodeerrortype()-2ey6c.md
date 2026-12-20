> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/distributed/distributedtargetinvocationdecoder/decodeerrortype()-2ey6c

# decodeErrorType()

**Framework:** Distributed  
**Kind:** Instance Method

Decode the specific error type that the distributed invocation target has recorded. Currently this effectively can only ever be `Error.self`.

> Not called by 'executeDistributedTarget' anymore, simply return nil

## Declaration

```swift
@export(implementation) mutating func decodeErrorType() throws -> (any Any.Type)?
```

<a id="discussion"></a>

## Discussion

If the target known to not be throwing, or no error type was recorded, the method should return `nil`.
