> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/buttonrepeatbehavior(_:)

# buttonRepeatBehavior(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+ · macOS 14.0+ · tvOS 17.0+ · visionOS 1.0+ · watchOS 10.0+

Sets whether buttons in this view should repeatedly trigger their actions on prolonged interactions.

## Declaration

```swift
nonisolated func buttonRepeatBehavior(_ behavior: ButtonRepeatBehavior) -> some View

```

## Parameters

- `behavior`: A value of `enabled` means that buttons should enable repeating behavior and a value of `disabled` means that buttons should disallow repeating behavior.

<a id="discussion"></a>

## Discussion

Apply this to buttons that increment or decrement a value or perform some other inherently iterative operation. Interactions such as pressing-and-holding on the button, holding the button’s keyboard shortcut, or holding down the space key while the button is focused will trigger this repeat behavior.

```swift
Button {
    playbackSpeed.advance(by: 1)
} label: {
    Label("Speed up", systemImage: "hare")
}
.buttonRepeatBehavior(.enabled)
```

This affects all system button styles, as well as automatically affects custom `ButtonStyle` conforming types. This does not automatically apply to custom `PrimitiveButtonStyle` conforming types, and the [buttonRepeatBehavior](../environmentvalues/buttonrepeatbehavior.md) value should be used to adjust their custom gestures as appropriate.

## See Also

### Creating buttons

- [Button](../button.md): A control that initiates an action.
- [buttonStyle(\_:)](buttonstyle%28__%29.md): Sets the style for buttons within this view to a button style with a custom appearance and standard interaction behavior.
- [buttonBorderShape(\_:)](buttonbordershape%28__%29.md): Sets the border shape for buttons in this view.
- [ButtonBorderShape](../buttonbordershape.md): A shape used to draw a button’s border.
- [ButtonRepeatBehavior](../buttonrepeatbehavior.md): The options for controlling the repeatability of button actions.
- [buttonRepeatBehavior](../environmentvalues/buttonrepeatbehavior.md): Whether buttons with this associated environment should repeatedly trigger their actions on prolonged interactions.
- [buttonSizing(\_:)](buttonsizing%28__%29.md): The preferred sizing behavior of buttons in the view hierarchy.
- [ButtonSizing](../buttonsizing.md): The sizing behavior of `Button`s and other button-like controls.
- [ButtonRole](../buttonrole.md): A value that describes the purpose of a button.
