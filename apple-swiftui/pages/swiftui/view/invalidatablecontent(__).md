> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/invalidatablecontent(_:)

# invalidatableContent(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+ · macOS 14.0+ · tvOS 17.0+ · visionOS 1.0+ · watchOS 10.0+

Mark the receiver as their content might be invalidated.

## Declaration

```swift
nonisolated func invalidatableContent(_ invalidatable: Bool = true) -> some View

```

## Parameters

- `invalidatable`: Whether the receiver content might be invalidated.

<a id="discussion"></a>

## Discussion

Use this modifier to annotate views that display values that are derived from the current state of your data and might be invalidated in response of, for example, user interaction.

The view will change its appearance when [invalidated](../redactionreasons/invalidated.md) is present in the environment.

In an interactive widget a view is invalidated from the moment the user interacts with a control on the widget to the moment when a new timeline update has been presented.

## See Also

### Managing view interaction

- [disabled(\_:)](disabled%28__%29.md): Adds a condition that controls whether someone can interact with this view.
- [isEnabled](../environmentvalues/isenabled.md): A Boolean value that indicates whether the view associated with this environment allows user interaction.
- [interactionActivityTrackingTag(\_:)](interactionactivitytrackingtag%28__%29.md): Sets a tag that you use for tracking interactivity.
