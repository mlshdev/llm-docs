> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/directtouchsystemgesturesdisabled(_:)

# directTouchSystemGesturesDisabled(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** Mac Catalyst 27.3+ · macOS 27.3+

Disables direct-touch system gestures.

## Declaration

```swift
@MainActor @preconcurrency func directTouchSystemGesturesDisabled(_ prefersDisabled: Bool = true) -> some View

```

## Parameters

- `prefersDisabled`: A Boolean value that indicates whether to disable multitouch system gestures.

<a id="discussion"></a>

## Discussion

On a Mac display that accepts direct touch, such as an iPad running Sidecar, multi-touch system gestures can take precedence over gestures in your app. Use this modifier when your app recognizes several simultaneous touches that the system would otherwise consume.

The following mixer shows a row of faders, each of which a person can drag at the same time. Three simultaneous drags would otherwise begin a system gesture, so the mixer disables system gestures that require three or more touches:

```swift
struct MixerView: View {
    @Binding var channels: [Channel]

    var body: some View {
        HStack {
            ForEach($channels) { $channel in
                FaderView(level: $channel.level)
            }
        }
        .directTouchSystemGesturesDisabled()
    }
}
```

Pass `false` to allow system gestures again, such as while your app presents UI that doesn’t require multi-touch gestures:

```swift
.directTouchSystemGesturesDisabled(false)
```

Although you apply this modifier to a view, it affects the window that contains the view: if any view in a window disables system gestures, they’re disabled throughout that window. A descendant can’t allow system gestures that an ancestor disables or vice versa.

This modifier has no effect on indirect gestures, such as those a person performs on a trackpad.

> **Note**

> You can indicate a preference with this modifier, but the system might or might not be able to honor that preference.

## See Also

### Taps and gestures

- [onTapGesture(count:perform:)](ontapgesture%28count_perform_%29.md): Adds an action to perform when this view recognizes a tap gesture.
- [onTapGesture(count:coordinateSpace:inputKinds:perform:)](ontapgesture%28count_coordinatespace_inputkinds_perform_%29.md): Adds an action to perform when this view recognizes a tap gesture, and provides the action with the location of the interaction.
- [onLongPressGesture(minimumDuration:maximumDistance:perform:onPressingChanged:)](onlongpressgesture%28minimumduration_maximumdistance_perform_onpressingchanged_%29.md): Adds an action to perform when this view recognizes a long press gesture.
- [onLongPressGesture(minimumDuration:maximumDistance:inputKinds:perform:onPressingChanged:)](onlongpressgesture%28minimumduration_maximumdistance_inputkinds_perform_onpressingchanged_%29.md): Adds an action to perform when this view recognizes a long press gesture.
- [onLongPressGesture(minimumDuration:perform:onPressingChanged:)](onlongpressgesture%28minimumduration_perform_onpressingchanged_%29.md): Adds an action to perform when this view recognizes a long press gesture.
- [onLongTouchGesture(minimumDuration:perform:onTouchingChanged:)](onlongtouchgesture%28minimumduration_perform_ontouchingchanged_%29.md): Adds an action to perform when this view recognizes a remote long touch gesture. A long touch gesture is when the finger is on the remote touch surface without actually pressing.
- [gesture(\_:)](gesture%28__%29.md): Attaches an [NSGestureRecognizerRepresentable](../nsgesturerecognizerrepresentable.md) to the view.
- [gesture(\_:isEnabled:)](gesture%28__isenabled_%29.md): Attaches a gesture to the view with a lower precedence than gestures defined by the view.
- [gesture(\_:name:isEnabled:)](gesture%28__name_isenabled_%29.md): Attaches a gesture to the view with a lower precedence than gestures defined by the view.
- [gesture(\_:including:)](gesture%28__including_%29.md): Attaches a gesture to the view with a lower precedence than gestures defined by the view.
- [highPriorityGesture(\_:including:)](highprioritygesture%28__including_%29.md): Attaches a gesture to the view with a higher precedence than gestures defined by the view.
- [highPriorityGesture(\_:isEnabled:)](highprioritygesture%28__isenabled_%29.md): Attaches a gesture to the view with a higher precedence than gestures defined by the view.
- [highPriorityGesture(\_:name:isEnabled:)](highprioritygesture%28__name_isenabled_%29.md): Attaches a gesture to the view with a higher precedence than gestures defined by the view.
- [simultaneousGesture(\_:including:)](simultaneousgesture%28__including_%29.md): Attaches a gesture to the view to process simultaneously with gestures defined by the view.
- [simultaneousGesture(\_:isEnabled:)](simultaneousgesture%28__isenabled_%29.md): Attaches a gesture to the view to process simultaneously with gestures defined by the view.
