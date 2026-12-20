> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/homeembeddednavigationdestination(for:destination:)

# homeEmbeddedNavigationDestination(for:destination:)

**Framework:** SwiftUI  
**Kind:** Instance Method  
**Availability:** iOS 27.2+ · iPadOS 27.2+

Defines the view to display when your extension pushes a value of the given type.

## Declaration

```swift
@MainActor @preconcurrency func homeEmbeddedNavigationDestination<D, Content>(for data: D.Type, @ContentBuilder destination: @escaping (D) -> Content) -> some View where D : Hashable, Content : View

```

## Parameters

- `data`: The type of value this destination handles.
- `destination`: A view builder that creates the view for a given value.

<a id="return-value"></a>

## Return Value

A view that handles navigation for the given type.

<a id="discussion"></a>

## Discussion

Use this modifier instead of `navigationDestination(for:destination:)` in your extension’s content. It works with both `HomeNavigator/push(_:title:)` and value-based navigation links.

For example, to register destinations on your root view:

```swift
MyRootView()
    .homeEmbeddedNavigationDestination(for: Route.self) { route in
        switch route {
        case .schedule: ScheduleView()
        }
    }
```
