> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/popupbuttonpickerstyle

# PopUpButtonPickerStyle

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** macOS 10.15+ (deprecated in 27.3)

A picker style that presents the options as a menu when the user presses a button.

> Use [MenuPickerStyle](menupickerstyle.md) instead.

## Declaration

```swift
struct PopUpButtonPickerStyle
```

<a id="overview"></a>

## Overview

Use this style when there are more than five options. Consider using [RadioGroupPickerStyle](radiogrouppickerstyle.md) when there are fewer than five options.

The button itself indicates the selected option. You can include additional controls in the set of options, such as a button to customize the list of options.

To apply this style to a picker, or to a view that contains pickers, use the [pickerStyle(\_:)](view/pickerstyle%28__%29.md) modifier.

<a id="Creating-the-picker-style"></a>

### Creating the picker style

- [init()](popupbuttonpickerstyle/init%28%29.md)

## Topics

### Initializers

- [init()](popupbuttonpickerstyle/init%28%29.md): Deprecated. Creates a pop-up button picker style.

## Relationships

### Conforms To

- [PickerStyle](pickerstyle.md)

## See Also

### Supporting types

- [DefaultPickerStyle](defaultpickerstyle.md): The default picker style, based on the picker’s context.
- [InlinePickerStyle](inlinepickerstyle.md): A `PickerStyle` where each option is displayed inline with other views in the current container.
- [MenuPickerStyle](menupickerstyle.md): A picker style that presents the options as a menu when the user presses a button, or as a submenu when nested within a larger menu.
- [NavigationLinkPickerStyle](navigationlinkpickerstyle.md): A picker style represented by a navigation link that presents the options by pushing a List-style picker view.
- [PalettePickerStyle](palettepickerstyle.md): A picker style that presents the options as a row of compact elements.
- [RadioGroupPickerStyle](radiogrouppickerstyle.md): A picker style that presents the options as a group of radio buttons.
- [SegmentedPickerStyle](segmentedpickerstyle.md): A picker style that presents the options in a segmented control.
- [TabsPickerStyle](tabspickerstyle.md): A picker style that presents options as segmented tabs.
- [WheelPickerStyle](wheelpickerstyle.md): A picker style that presents the options in a scrollable wheel that shows the selected option and a few neighboring options.
