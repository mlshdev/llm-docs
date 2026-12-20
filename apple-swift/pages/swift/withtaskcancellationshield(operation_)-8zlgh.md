> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/withtaskcancellationshield(operation:)-8zlgh

# withTaskCancellationShield(operation:)

**Framework:** Swift  
**Kind:** Function  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+ · macOS 27.0+ · tvOS 27.0+ · visionOS 27.0+ · watchOS 27.0+

Enters a scope in which a task cancellation shield is active.

## Declaration

```swift
nonisolated(nonsending) func withTaskCancellationShield<Value, Failure>(operation: nonisolated(nonsending) () async throws(Failure) -> Value) async throws(Failure) -> Value where Failure : Error
```

<a id="discussion"></a>

## Discussion

Cancellation shields are primarily used to ensure some cleanup code will definitely run, even if the context in which the cleanup functions are called from is a cancelled task, and the functions may otherwise return early (due to observing the cancellation of the current task).

For example, a resource cleanup function might internally check for cancellation, which could cause it to skip important cleanup work:

```swift
let resource = await makeResource()
defer {
  await withTaskCancellationShield {
    await resource.finish() // runs to completion, even if task was cancelled earlier
  }
}

struct Resource {
  func finish() {
    guard !Task.isCancelled() else { return } // returns early if task was cancelled!
    // real work happens here
  }
```

While inside a cancellation shield, `Task.isCancelled` returns `false` and `Task.checkCancellation()` does not throw, even if the surrounding task has been cancelled. Similarly task cancellation handlers do not trigger while executing in a shielded block of code.

Once the shield scope exits, the task’s actual cancellation status becomes observable again. Cancellation shields to not prevent the task from becoming cancelled, but only prevent observing the cancellation while executing inside a shielded scope.

Cancellation shields also prevent cancellation from propagating to child tasks created within the shielded scope:

```swift
let task = Task {
  withUnsafeCurrentTask { $0?.cancel() } // cancel the task

  await withTaskCancellationShield {
    // Child tasks created here do NOT observe the parent's cancellation
    // and therefore start as not cancelled. They can be individually cancelled though.
    await withTaskGroup(of: Void.self) { group in
      group.addTask {
        print(Task.isCancelled) // false
      }
      for await _ in group {}

      group.cancelAll() // explicitly cancelling the group does cancel child tasks of the group
      group.addTask {
        print(Task.isCancelled) // true
      }
    }
  }
}
```

Note that shielding the `addTask` call itself does not shield the child task:

```swift
await withTaskGroup(of: Void.self) { group in
  group.cancelAll()
  withTaskCancellationShield {
    group.addTask { print(Task.isCancelled) } // true - child IS cancelled
  }
  group.addTask {
    withTaskCancellationShield { print(Task.isCancelled) } // false - shielded inside child
  }
}
```

## See Also

### Task Cancellation

- [isCancelled](task/iscancelled-swift.type.property.md): Conforms when `Success` is `Never` and `Failure` is `Never`. A Boolean value that indicates whether the task should stop executing.
- [cancel()](task/cancel%28%29.md): Conforms when `Success` conforms to `Sendable` and `Failure` conforms to `Error`. Cancels this task.
- [checkCancellation()](task/checkcancellation%28%29.md): Conforms when `Success` is `Never` and `Failure` is `Never`. Throws an error if the task was canceled.
- [CancellationError](cancellationerror.md): An error that indicates a task was canceled.
- [withTaskCancellationHandler(operation:onCancel:)](withtaskcancellationhandler%28operation_oncancel_%29.md): Execute an operation with a cancellation handler that’s immediately invoked if the current task is canceled.
- [withTaskCancellationHandler(operation:onCancel:isolation:)](withtaskcancellationhandler%28operation_oncancel_isolation_%29.md): Execute an operation with a cancellation handler that’s immediately invoked if the current task is canceled.
- [withTaskCancellationShield(operation:)](withtaskcancellationshield%28operation_%29-2lzl8.md): Enters a scope in which a task cancellation shield is active.
- [hasActiveCancellationShield](task/hasactivecancellationshield.md): Conforms when `Success` is `Never` and `Failure` is `Never`. Checks if the current task is executing in a scope with a task cancellation shield activated by the `withTaskCancellationShield(operation:)-(()->Value)` function.
