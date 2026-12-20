> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/sceneaccessory(content:)

# sceneAccessory(content:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.0+ · iPadOS 27.0+

Defines any scene accessories associated with `self`.

## Declaration

```swift
nonisolated func sceneAccessory<C>(@ContentBuilder content: () -> C) -> some View where C : SceneAccessoryContent

```

<a id="discussion"></a>

## Discussion

A scene accessory declares supplementary content that the system presents on the app’s behalf when an associated piece of system functionality becomes available, for example when an external display is connected. The app declares what content to provide; the system decides when and where to present it. Scene accessories enhance the app’s experience when available, but the app must remain fully functional without them.

For example, you can define a scene accessory for previewing a non-interactive presentation, which may be presented when an external display is connected:

```swift
struct RootView: View {
    var document: PresentationDocument

    var body: some View {
        PresentationDocumentView(document: document)
            .sceneAccessory {
                ExternalNonInteractiveAccessory {
                    PresentationPreview(document: document)
                }
            }
    }
}
```

Use the [onAvailabilityChange(perform:)](../sceneaccessorycontent/onavailabilitychange%28perform_%29.md) modifier to observe a scene accessory’s system-determined availability. Observe the lifecycle of the accessory’s content using [onAppear(perform:)](onappear%28perform_%29.md), [onDisappear(perform:)](ondisappear%28perform_%29.md), and [scenePhase](../environmentvalues/scenephase.md).

For example, you can present various controls based on the scene accessory’s current state:

```swift
struct RootView: View {
    @State private var isEnabled = false
    @State private var isAvailable = false
    @State private var isPresented = false
    var document: PresentationDocument

    var body: some View {
        PresentationDocumentView(document: document)
            .toolbar {
                if isAvailable {
                    // Include a toolbar button to enable the
                    // scene accessory when a display is available.
                    SecondaryDisplayToggle(isEnabled: $isEnabled)

                    // Include additional toolbar controls once the
                    // accessory is presented.
                    if isPresented {
                        SecondaryDisplayControls()
                    }
                }
            }
            .sceneAccessory {
                ExternalNonInteractiveAccessory(
                    isEnabled: $isEnabled
                ) {
                    PresentationPreview(document: document)
                        .onAppear { isPresented = true }
                        .onDisappear { isPresented = false }
                }
                .onAvailabilityChange { newValue in
                    isAvailable = newValue
                }
            }
    }
}
```

## See Also

### Presenting content on an external display

- [CameraCaptureAccessory](../cameracaptureaccessory.md): A scene accessory that presents content during camera capture.
- [SceneAccessoryContent](../sceneaccessorycontent.md): Conforming types represent items which define content for scene accessories.
- [ExternalNonInteractiveAccessory](../externalnoninteractiveaccessory.md): A scene accessory that presents non-interactive content on an external display.
