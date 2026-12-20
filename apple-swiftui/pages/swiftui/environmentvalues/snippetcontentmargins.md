> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/environmentvalues/snippetcontentmargins

# snippetContentMargins

**Framework:** AppIntents  
**Kind:** Instance Property  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+ · tvOS 27.3+ · visionOS 27.3+ · watchOS 27.3+

The default content margins of the snippet being rendered.

## Declaration

```swift
var snippetContentMargins: EdgeInsets { get }
```

<a id="discussion"></a>

## Discussion

The value is the same whether or not the snippet applies it: after `EntitySnippetContent/contentMarginsDisabled(_:)`, use it with `padding(_:)` to apply the margins to part of your view. It is zero for snippets that don’t apply content margins.
