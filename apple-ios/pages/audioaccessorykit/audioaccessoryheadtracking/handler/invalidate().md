> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/handler/invalidate()

# invalidate()

**Framework:** AudioAccessoryKit  
**Kind:** Instance Method  
**Availability:** iOS 27.0+

Notifies the handler when the head-tracking session ends.

## Declaration

```swift
func invalidate()
```

<a id="discussion"></a>

## Discussion

The system calls this method when the session ends. Release the session associated to the original [activate(for:)](activate%28for_%29.md) call; after the invocation of this method, the handler no longer receives state or forwards sensor data.

## See Also

### Handling the session life cycle

- [activate(for:)](activate%28for_%29.md): Notifies the handler that a head-tracking session starts.
