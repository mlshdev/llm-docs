> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/documentgroup/init(viewer:makereadabledocument:)

# init(viewer:makeReadableDocument:)

**Framework:** SwiftUI  
**Kind:** Initializer  
**Availability:** iOS 27.0+ · iPadOS 27.0+ · Mac Catalyst 27.0+ · macOS 27.0+ · visionOS 27.0+

Creates a document group capable of opening and viewing read-only documents.

## Declaration

```swift
nonisolated init(@ContentBuilder viewer: @escaping (Document) -> Content, makeReadableDocument: @escaping @MainActor (URLDocumentConfiguration, DocumentCreationContext) async throws -> Document)
```

## Parameters

- `viewer`: The viewing UI for the provided document.
- `makeReadableDocument`: A closure that creates the document instance. Throw `CancellationError` to indicate that document opening was cancelled.

## See Also

### Creating a document group

- [init(allowCreating:editor:makeDocument:)](init%28allowcreating_editor_makedocument_%29.md): Conforms when `Document` conforms to `Observable`, `Document` conforms to `Document`, `Content` conforms to `View`, `Document.Reader.Source` is `URL`, and `Document.Writer.Destination` is `URL`. Creates a document group capable of creating, viewing, and editing documents.
- [init(newDocument:editor:)](init%28newdocument_editor_%29.md): Deprecated. Conforms when `Document` conforms to `FileDocument` and `Content` conforms to `View`. Creates a document group for creating and editing file documents.
- [init(viewing:viewer:)](init%28viewing_viewer_%29.md): Deprecated. Conforms when `Document` conforms to `FileDocument` and `Content` conforms to `View`. Creates a document group capable of viewing file documents.
