> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/audioaccessorykit/audioaccessoryheadtracking/handler/handleaccessorysensormessage(_:)

# handleAccessorySensorMessage(\_:)

**Framework:** AudioAccessoryKit  
**Kind:** Instance Method  
**Availability:** iOS 27.0+

Notifies the handler when your transport extension sends a message.

## Declaration

```swift
func handleAccessorySensorMessage(_ message: TransportMessage)
```

## Parameters

- `message`: The message that your transport extension sends.

<a id="discussion"></a>

## Discussion

Use this method to handle messages from your transport extension other than sensor data, such as configuration acknowledgements or vendor-specific messages.
