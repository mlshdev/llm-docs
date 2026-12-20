> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/referencefiledocumentconfiguration

# ReferenceFileDocumentConfiguration

**Framework:** SwiftUI  
**Kind:** Structure  
**Availability:** iOS 14.0+ (deprecated in 27.3) · iPadOS 14.0+ (deprecated in 27.3) · Mac Catalyst 14.0+ (deprecated in 27.3) · macOS 11.0+ (deprecated in 27.3) · visionOS 1.0+

The properties of an open reference file document.

> Use Document protocol and URLDocumentConfiguration instead.

## Declaration

```swift
@MainActor @preconcurrency struct ReferenceFileDocumentConfiguration<Document> where Document : ReferenceFileDocument
```

<a id="overview"></a>

## Overview

You receive an instance of this structure when you create a [DocumentGroup](documentgroup.md) with a reference file type. Use it to access the document in your viewer or editor.

## Topics

### Getting and setting the document

- [document](referencefiledocumentconfiguration/document.md): Deprecated. The current document model.
- [$document](referencefiledocumentconfiguration/$document.md): Deprecated.

### Getting document properties

- [fileURL](referencefiledocumentconfiguration/fileurl.md): Deprecated. The URL of the open file document.
- [isEditable](referencefiledocumentconfiguration/iseditable.md): Deprecated. A Boolean that indicates whether you can edit the document.

## See Also

### Deprecated structures

- [FileDocumentConfiguration](filedocumentconfiguration.md): Deprecated. The properties of an open file document.
- [FileDocumentReadConfiguration](filedocumentreadconfiguration.md): Deprecated. The configuration for reading file contents.
- [FileDocumentWriteConfiguration](filedocumentwriteconfiguration.md): Deprecated. The configuration for serializing file contents.
