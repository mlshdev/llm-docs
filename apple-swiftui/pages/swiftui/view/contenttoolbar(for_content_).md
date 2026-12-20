> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/contenttoolbar(for:content:)

# contentToolbar(for:content:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 18.4+ · iPadOS 18.4+ · Mac Catalyst 18.4+ · macOS 15.4+ · tvOS 18.4+ · visionOS 2.4+ · watchOS 11.4+

Populates the toolbar of the specified content view type with the views you provide.

## Declaration

```swift
nonisolated func contentToolbar<Content>(for placement: ContentToolbarPlacement, @ContentBuilder content: () -> Content) -> some View where Content : View

```

## Parameters

- `content`: The views representing the content of the toolbar.

<a id="discussion"></a>

## Discussion

Use this modifier to add toolbar content that remains consistent regardless of the content view.

Unlike the toolbar modifier, which configures the toolbar of the modified view’s container, the `contentToolbar` modifier configures the toolbar within the modified view’s content instead. This means that the `contentToolbar` modifier should generally be applied directly to a container view, instead of to the content within a container view. For example, to configure the toolbar of tab view’s sidebar, apply the `contentToolbar` modifier to the `TabView` itself, not to any of the tabs within the `TabView`.

The example below adds a button to the tab view sidebar.

```swift
TabView {
    Tab("Home", systemImage: "house") {
        HomeView()
    }

    Tab("Alerts", systemImage: "bell") {
        AlertsView()
    }

    TabSection("Categories") {
        Tab("Climate", systemImage: "fan") {
            ClimateView()
        }

        Tab("Lights", systemImage: "lightbulb") {
            LightsView()
        }
    }
}
.tabViewStyle(.sidebarAdaptable)
.contentToolbar(for: .tabViewSidebar) {
    DisconnectDevicesButton()
}
```

## See Also

### Toolbars

- [toolbar(content:)](toolbar%28content_%29.md): Populates the toolbar or navigation bar with the specified items.
- [toolbar(id:content:)](toolbar%28id_content_%29.md): Populates the toolbar or navigation bar with the specified items, allowing for user customization.
- [toolbar(removing:)](toolbar%28removing_%29.md): Remove a toolbar item present by default
- [toolbarVisibility(\_:for:)](toolbarvisibility%28__for_%29.md): Specifies the visibility of a bar managed by SwiftUI.
- [toolbarBackgroundVisibility(\_:for:)](toolbarbackgroundvisibility%28__for_%29.md): Specifies the preferred visibility of backgrounds on a bar managed by SwiftUI.
- [toolbarItemHidden(\_:)](toolbaritemhidden%28__%29.md): Hides an individual view within a control group toolbar item.
- [toolbarForegroundStyle(\_:for:)](toolbarforegroundstyle%28__for_%29.md): Specifies the preferred foreground style of bars managed by SwiftUI.
- [toolbarColorScheme(\_:for:)](toolbarcolorscheme%28__for_%29.md): Specifies the preferred color scheme of a bar managed by SwiftUI.
- [toolbarOverflowMenu(content:)](toolbaroverflowmenu%28content_%29.md): Configures the overflow menu of a toolbar.
- [toolbarRole(\_:)](toolbarrole%28__%29.md): Configures the semantic role for the content populating the toolbar.
- [toolbarContainerBehavior(\_:)](toolbarcontainerbehavior%28__%29.md): Whether the container this modifier is applied to acts as a toolbar container, reading the toolbar content of its child views and placing that content into its own bar.
- [toolbarMinimizationBehavior(\_:for:)](toolbarminimizationbehavior%28__for_%29.md): Sets the minimize behavior for the specified bars.
- [toolbarMinimizationRestoration(\_:for:)](toolbarminimizationrestoration%28__for_%29.md): Sets the restoration behavior for the specified bars during minimization.
- [toolbarMinimizationSafeAreaAdjustment(\_:for:)](toolbarminimizationsafeareaadjustment%28__for_%29.md): Sets the safe area adjustment for the specified bars during minimization.
- [toolbarTitleAlignment(\_:)](toolbartitlealignment%28__%29.md): Sets the preferred alignment of the navigation bar’s title.
