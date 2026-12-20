> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/contentmarginguide

# ContentMarginGuide

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 27.1+ · iPadOS 27.1+ · Mac Catalyst 27.1+ · macOS 27.1+ · tvOS 27.1+ · visionOS 27.1+ · watchOS 27.1+

A guide for resolving the content margins for a view.

## Declaration

```swift
struct ContentMarginGuide
```

<a id="overview"></a>

## Overview

Apply a guide to a view with the [contentMargins(for:edges:alignment:)](view/contentmargins%28for_edges_alignment_%29.md) modifier, or read its value from a [GeometryProxy](geometryproxy.md). SwiftUI provides [container](contentmarginguide/container.md).

## Topics

### Getting the container

- [container](contentmarginguide/container.md): The margins of the container the view is in.

## See Also

### Setting margins

- [contentMargins(\_:for:)](view/contentmargins%28__for_%29.md): Configures the content margin for a provided placement.
- [contentMargins(\_:\_:for:)](view/contentmargins%28____for_%29.md): Configures the content margin for a provided placement.
- [ContentMarginPlacement](contentmarginplacement.md): The placement of margins.
- [contentMargins(for:edges:alignment:)](view/contentmargins%28for_edges_alignment_%29.md): Insets the content of this view by a content margin guide.
