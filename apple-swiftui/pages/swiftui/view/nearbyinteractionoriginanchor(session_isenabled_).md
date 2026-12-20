> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/nearbyinteractionoriginanchor(session:isenabled:)

# nearbyInteractionOriginAnchor(session:isEnabled:)

**Framework:** NearbyInteraction  
**Kind:** Instance Method  
**Availability:** iOS 27.2+ · iPadOS 27.2+

Specifies this view as the reference body for the nearby interaction session’s angle calculations.

## Declaration

```swift
nonisolated func nearbyInteractionOriginAnchor(session: NISession, isEnabled: Bool = true) -> some View

```

## Parameters

- `session`: The session to specify this view as the body of.
- `isEnabled`: Whether this view should be the session’s body.

<a id="discussion"></a>

## Discussion

```swift
@State private var session = NISession()

var body: some View {
    MyView()
        .nearbyInteractionOriginAnchor(session: session)
}
```

If more than one view specifies itself as the body of the same session, the most recent one to do so becomes the body. Once a view stops being the body, whether because it disappeared or because `isEnabled` became `false`, the session has no body until some view specifies one again.

Use `isEnabled` to pick between views which are all on screen. For example, an app might anchor angles to a compact indicator, except while showing a full-screen finding experience, when it anchors to that instead:

```swift
ZStack {
    CompactIndicator()
        .nearbyInteractionOriginAnchor(
            session: session, isEnabled: !isFinding)
    FindingView()
        .nearbyInteractionOriginAnchor(
            session: session, isEnabled: isFinding)
}
```

## See Also

### Getting location information

- [LocationButton](https://developer.apple.com/documentation/corelocationui/locationbutton): A SwiftUI button that grants one-time location authorization.
- [Map](https://developer.apple.com/documentation/mapkit/map): A view that displays an embedded map interface.
- [deviceMotionAnchor(manager:isEnabled:)](devicemotionanchor%28manager_isenabled_%29.md): Specifies this view as the reference body for the motion manager’s device-motion calculations.
- [locationHeadingAnchor(manager:isEnabled:)](locationheadinganchor%28manager_isenabled_%29.md): Specifies this view as the reference body for the location manager’s heading calculations.
- [mapStyle(\_:)](mapstyle%28__%29.md): Specifies the map style to be used.
- [mapScope(\_:)](mapscope%28__%29.md): Creates a mapScope that SwiftUI uses to connect map controls to an associated map.
- [mapFeatureSelectionDisabled(\_:)](mapfeatureselectiondisabled%28__%29.md): Specifies which map features should have selection disabled.
- [mapFeatureSelectionAccessory(\_:)](mapfeatureselectionaccessory%28__%29.md): Specifies the selection accessory to display for a `MapFeature`
- [mapFeatureSelectionContent(content:)](mapfeatureselectioncontent%28content_%29.md): Specifies a custom presentation for the currently selected feature.
- [mapControls(\_:)](mapcontrols%28__%29.md): Configures all `Map` views in the associated environment to have standard size and position controls
- [mapControlVisibility(\_:)](mapcontrolvisibility%28__%29.md): Configures all Map controls in the environment to have the specified visibility
- [mapCameraKeyframeAnimator(trigger:keyframes:)](mapcamerakeyframeanimator%28trigger_keyframes_%29.md): Uses the given keyframes to animate the camera of a `Map` when the given trigger value changes.
- [lookAroundViewer(isPresented:scene:allowsNavigation:showsRoadLabels:pointsOfInterest:onDismiss:)](lookaroundviewer%28ispresented_scene_allowsnavigation_showsroadlabels_pointsofinterest_ondismiss_%29.md)
- [lookAroundViewer(isPresented:initialScene:allowsNavigation:showsRoadLabels:pointsOfInterest:onDismiss:)](lookaroundviewer%28ispresented_initialscene_allowsnavigation_showsroadlabels_pointsofinterest_ondismiss_%29.md)
- [onMapCameraChange(frequency:\_:)](onmapcamerachange%28frequency___%29.md): Performs an action when Map camera framing changes
