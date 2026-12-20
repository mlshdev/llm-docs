> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/tabitem(_:)

# tabItem(\_:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 13.0+ (deprecated in 27.3) · iPadOS 13.0+ (deprecated in 27.3) · Mac Catalyst 13.0+ (deprecated in 27.3) · macOS 10.15+ (deprecated in 27.3) · tvOS 13.0+ (deprecated in 27.3) · visionOS 1.0+ · watchOS 7.0+ (deprecated in 27.3)

Sets the tab bar item associated with this view.

> Use \`Tab(title:image:value:content:)\` and related initializers instead

## Declaration

```swift
nonisolated func tabItem<V>(@ContentBuilder _ label: () -> V) -> some View where V : View

```

## Parameters

- `label`: The tab bar item to associate with this view.

<a id="discussion"></a>

## Discussion

Use `tabItem(_:)` to configure a view as a tab bar item in a [TabView](../tabview.md). The example below adds two views as tabs in a [TabView](../tabview.md):

```swift
struct View1: View {
    var body: some View {
        Text("View 1")
    }
}

struct View2: View {
    var body: some View {
        Text("View 2")
    }
}

struct TabItem: View {
    var body: some View {
        TabView {
            View1()
                .tabItem {
                    Label("Menu", systemImage: "list.dash")
                }

            View2()
                .tabItem {
                    Label("Order", systemImage: "square.and.pencil")
                }
        }
    }
}
```

![A screenshot of a two views configured as tab items in a tab](https://developer.apple.com/images/com.apple.SwiftUI/SwiftUI-View-tabItem@2x.png)

## See Also

### Presenting views in tabs

- [Enhancing your app’s content with tab navigation](../enhancing-your-app-content-with-tab-navigation.md): Keep your app content front and center while providing quick access to navigation using the tab bar.
- [TabView](../tabview.md): A view that switches between multiple child views using interactive user interface elements.
- [Tab](../tab.md): The content for a tab and the tab’s associated tab item in a tab view.
- [TabRole](../tabrole.md): A value that defines the purpose of the tab.
- [TabSection](../tabsection.md): A container that you can use to add hierarchy within a tab view.
- [tabViewStyle(\_:)](tabviewstyle%28__%29.md): Sets the style for the tab view within the current environment.
