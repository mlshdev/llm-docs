> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrary/disablesharedphotostreamssupport

# disableSharedPhotoStreamsSupport

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Type Method

Disables shared photo streams notifications and asset retrieval.

## Declaration

```objectivec
+ (void) disableSharedPhotoStreamsSupport;
```

<a id="Discussion"></a>

## Discussion

Shared photo streams can generate frequent notifications. Use this method to disable support if appropriate for your app.

Apps compiled against versions of iOS prior to iOS 6.0 do not have support for shared photo streams.
