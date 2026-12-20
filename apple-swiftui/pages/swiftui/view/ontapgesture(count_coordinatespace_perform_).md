> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/ontapgesture(count:coordinatespace:perform:)

# onTapGesture(count:coordinateSpace:perform:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 17.0+ · iPadOS 17.0+ · Mac Catalyst 17.0+ · macOS 14.0+ · visionOS 1.0+ · watchOS 10.0+

Adds an action to perform when this view recognizes a tap gesture, and provides the action with the location of the interaction.

## Declaration

```swift
nonisolated func onTapGesture(count: Int = 1, coordinateSpace: some CoordinateSpaceProtocol = .local, perform action: @escaping (CGPoint) -> Void) -> some View

```

## Parameters

- `count`: The number of taps or clicks required to trigger the action closure provided in `action`. Defaults to `1`.
- `coordinateSpace`: The coordinate space in which to receive location values. Defaults to [CoordinateSpace.local](../coordinatespace/local.md).
- `action`: The action to perform. This closure receives an input that indicates where the interaction occurred.

<a id="discussion"></a>

## Discussion

Use this method to perform the specified `action` when the user clicks or taps on the modified view `count` times. The action closure receives the location of the interaction.

> **Note**

> If you create a control that’s functionally equivalent to a [Button](../button.md), use [ButtonStyle](../buttonstyle.md) to create a customized button instead.

The following code adds a tap gesture to a [Circle](../circle.md) that toggles the color of the circle based on the tap location.

```swift
struct TapGestureExample: View {
    @State private var location: CGPoint = .zero

    var body: some View {
        Circle()
            .fill(self.location.y > 50 ? Color.blue : Color.red)
            .frame(width: 100, height: 100, alignment: .center)
            .onTapGesture { location in
                self.location = location
            }
    }
}
```

## See Also

### Deprecated

- [MagnificationGesture](../magnificationgesture.md): Deprecated. A gesture that recognizes a magnification motion and tracks the amount of magnification.
- [RotationGesture](../rotationgesture.md): Deprecated. A gesture that recognizes a rotation motion and tracks the angle of the rotation.
