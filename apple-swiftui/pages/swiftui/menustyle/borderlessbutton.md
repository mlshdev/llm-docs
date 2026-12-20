> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/menustyle/borderlessbutton

# borderlessButton

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** iOS 14.0+ (deprecated in 27.3) · iPadOS 14.0+ (deprecated in 27.3) · Mac Catalyst 14.0+ (deprecated in 27.3) · macOS 11.0+ (deprecated in 27.3) · tvOS 17.0+ (deprecated in 27.3) · visionOS 1.0+ (deprecated in 27.3)

A menu style that displays a borderless button that toggles the display of the menu’s contents when pressed.

> Use [menuStyle(\_:)](../view/menustyle%28__%29.md) with [button](button.md) and [buttonStyle(\_:)](https://developer.apple.com/documentation/swiftui/view/buttonstyle%28_:%29-66fbx) with [borderless](../primitivebuttonstyle/borderless.md).

## Declaration

```swift
@export(implementation) nonisolated static var borderlessButton: BorderlessButtonMenuStyle { get }
```

<a id="discussion"></a>

## Discussion

On macOS, the button optionally displays an arrow indicating that it presents a menu.

Pressing and then dragging into the contents triggers the chosen action on release.

## See Also

### Deprecated

- [borderedButton](borderedbutton.md): Deprecated. Conforms when `Self` is `BorderedButtonMenuStyle`. A menu style that displays a bordered button that toggles the display of the menu’s contents when pressed.
- [BorderlessButtonMenuStyle](../borderlessbuttonmenustyle.md): Deprecated. A menu style that displays a borderless button that toggles the display of the menu’s contents when pressed.
- [BorderedButtonMenuStyle](../borderedbuttonmenustyle.md): Deprecated. A menu style that displays a bordered button that toggles the display of the menu’s contents when pressed.
