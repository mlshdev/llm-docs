> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/menustyle/borderedbutton

# borderedButton

**Framework:** SwiftUI  
**Kind:** Type Property  
**Availability:** macOS 11.0+ (deprecated in 27.3)

A menu style that displays a bordered button that toggles the display of the menu’s contents when pressed.

> Use [menuStyle(\_:)](../view/menustyle%28__%29.md) with [button](button.md) and [buttonStyle(\_:)](https://developer.apple.com/documentation/swiftui/view/buttonstyle%28_:%29-66fbx) with [bordered](../primitivebuttonstyle/bordered.md).

## Declaration

```swift
@MainActor @export(implementation) @preconcurrency static var borderedButton: BorderedButtonMenuStyle { get }
```

<a id="discussion"></a>

## Discussion

On macOS, the button displays an arrow indicating that it presents a menu.

Pressing and then dragging into the contents triggers the chosen action on release.

## See Also

### Deprecated

- [borderlessButton](borderlessbutton.md): Deprecated. Conforms when `Self` is `BorderlessButtonMenuStyle`. A menu style that displays a borderless button that toggles the display of the menu’s contents when pressed.
- [BorderlessButtonMenuStyle](../borderlessbuttonmenustyle.md): Deprecated. A menu style that displays a borderless button that toggles the display of the menu’s contents when pressed.
- [BorderedButtonMenuStyle](../borderedbuttonmenustyle.md): Deprecated. A menu style that displays a bordered button that toggles the display of the menu’s contents when pressed.
