> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/task/iscancelled-swift.type.property

# isCancelled

**Framework:** Swift  
**Kind:** Type Property  
**Availability:** iOS 13.0+ · iPadOS 13.0+ · Mac Catalyst 13.0+ · macOS 10.15+ · tvOS 13.0+ · visionOS 1.0+ · watchOS 6.0+

A Boolean value that indicates whether the task should stop executing.

## Declaration

```swift
static var isCancelled: Bool { get }
```

<a id="discussion"></a>

## Discussion

After the value of this property becomes `true`, it remains `true` indefinitely. There is no way to uncancel a task.

<a id="Interaction-with-Task-Cancellation-Shields"></a>

### Interaction with Task Cancellation Shields

Cancellation may be suppressed by an active task cancellation shield (`withTaskCancellationShield(operation:)-(()->Value)`), which may cause `isCancelled` to return `false` even though the task has been cancelled externally.

> **See Also**

> [checkCancellation()](checkcancellation%28%29.md)

> **See Also**

> `withTaskCancellationShield(operation:)-(()->Value)`

## See Also

### Task Cancellation

- [cancel()](cancel%28%29.md): Conforms when `Success` conforms to `Sendable` and `Failure` conforms to `Error`. Cancels this task.
- [checkCancellation()](checkcancellation%28%29.md): Conforms when `Success` is `Never` and `Failure` is `Never`. Throws an error if the task was canceled.
- [CancellationError](../cancellationerror.md): An error that indicates a task was canceled.
- [withTaskCancellationHandler(operation:onCancel:)](../withtaskcancellationhandler%28operation_oncancel_%29.md): Execute an operation with a cancellation handler that’s immediately invoked if the current task is canceled.
- [withTaskCancellationHandler(operation:onCancel:isolation:)](../withtaskcancellationhandler%28operation_oncancel_isolation_%29.md): Execute an operation with a cancellation handler that’s immediately invoked if the current task is canceled.
- [withTaskCancellationShield(operation:)](../withtaskcancellationshield%28operation_%29-8zlgh.md): Enters a scope in which a task cancellation shield is active.
- [withTaskCancellationShield(operation:)](../withtaskcancellationshield%28operation_%29-2lzl8.md): Enters a scope in which a task cancellation shield is active.
- [hasActiveCancellationShield](hasactivecancellationshield.md): Conforms when `Success` is `Never` and `Failure` is `Never`. Checks if the current task is executing in a scope with a task cancellation shield activated by the `withTaskCancellationShield(operation:)-(()->Value)` function.
