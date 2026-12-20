> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/devicehinge

# DeviceHinge

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

A type encapsulating the state of a single hinge.

## Declaration

```swift
struct DeviceHinge
```

<a id="overview"></a>

## Overview

A hinge provides its angle along with a status determined by the system based on the current angle and device orientation. You use this type with the [onHingeChange(isEnabled:\_:)](view/onhingechange%28isenabled___%29.md) modifier.

```swift
@State private var hinge: DeviceHinge? = nil

var body: some View {
    VStack {
        if let hinge {
            AngleDisplayView(angle: hinge.angle)
            StatusDisplayView(status: hinge.status)
        } else {
            ContentUnavailableView(
                "Hinge Unavailable",
                systemImage: "rectangle.split.2x1")
        }
    }
    .onHingeChange { _, newContext in
        hinge = newContext.hinge
    }
}
```

In the example above, the current angle and status of the hinge will be displayed in the app as you interact with the hinge.

> **Important**

> Use hinge updates when your app treats the hinge as input, such as driving an animation that responds to granular hinge angle changes, controlling a game, or showing the current angle. Hinge updates arrive while the hinge is moving, at a pace the system sets.
>
> Don’t use hinge updates for layout. To adapt your layout to the fold, use [ArrangementView](arrangementview.md) or [ReservedRegion](reservedregion.md) instead. Reserved region updates arrive during a layout pass, which might be animated.

## Topics

### Getting hinge information

- [angle](devicehinge/angle.md): Current angle of the hinge.
- [status](devicehinge/status-swift.property.md): Current status of the hinge.
- [DeviceHinge.Status](devicehinge/status-swift.struct.md): The status of an individual hinge.

## Relationships

### Conforms To

- [Equatable](https://developer.apple.com/documentation/swift/equatable)
- [Hashable](https://developer.apple.com/documentation/swift/hashable)
- [Sendable](https://developer.apple.com/documentation/swift/sendable)
- [SendableMetatype](https://developer.apple.com/documentation/swift/sendablemetatype)

## See Also

### Responding to hinge angle changes

- [onHingeChange(isEnabled:\_:)](view/onhingechange%28isenabled___%29.md): Adds an action to perform when the hinge context of the view hierarchy changes.
- [DeviceHingeContext](devicehingecontext.md): A type describing the context of hinges on the device.
