> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/distributed/distributedtargetinvocationdecoder/decodereturntype()-4zo48

# decodeReturnType()

**Framework:** Distributed  
**Kind:** Instance Method

Attempt to decode the known return type of the distributed invocation.

> Not called by 'executeDistributedTarget' anymore, simply return nil

## Declaration

```swift
@export(implementation) mutating func decodeReturnType() throws -> (any Any.Type)?
```

<a id="discussion"></a>

## Discussion

It is legal to implement this by returning `nil`, and then the system will take the concrete return type from the located function signature.
