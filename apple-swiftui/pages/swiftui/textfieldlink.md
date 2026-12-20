> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/textfieldlink

# TextFieldLink

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** watchOS 9.0+

A control that requests text input from the user when pressed.

## Declaration

```swift
nonisolated struct TextFieldLink<Label> where Label : View
```

<a id="overview"></a>

## Overview

A `TextFieldLink` should be used to request text input from the user through a button interface.

## Topics

### Creating a text field link

- [init(\_:prompt:onSubmit:)](textfieldlink/init%28__prompt_onsubmit_%29.md): Conforms when `Label` is `Text`. Creates a TextFieldLink which when pressed will request text input from the user.
- [init(prompt:label:onSubmit:)](textfieldlink/init%28prompt_label_onsubmit_%29.md): Conforms when `Label` conforms to `View`. Creates a TextFieldLink which when pressed will request text input from the user.

## Relationships

### Conforms To

- [View](view.md)

## See Also

### Getting text input

- [Building rich SwiftUI text experiences](building-rich-swiftui-text-experiences.md): Build an editor for formatted text using SwiftUI text editor views and attributed strings.
- [TextField](textfield.md): A control that displays an editable text interface.
- [textFieldStyle(\_:)](view/textfieldstyle%28__%29.md): Sets the style for text fields within this view.
- [SecureField](securefield.md): A control into which people securely enter private text.
- [TextEditor](texteditor.md): A view that can display and edit long-form text.
