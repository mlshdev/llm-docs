> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/backgroundtask/relevantshortcut

# relevantShortcut

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** watchOS 9.0+

A background task used to periodically donate relevant Siri shortcuts.

## Declaration

```swift
static var relevantShortcut: BackgroundTask<Void, Void> { get }
```

## See Also

### Updating intents and shortcuts

- [intentDidRun](intentdidrun.md): A background task used to update your app after a SiriKit intent runs.
