> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/assetslibrary/alassetslibrary/authorizationstatus

# authorizationStatus

**Interface language:** Objective-C

**Framework:** Assets Library  
**Kind:** Type Method

Returns photo data authorization status for this application.

## Declaration

```objectivec
+ (ALAuthorizationStatus) authorizationStatus;
```

<a id="return-value"></a>

## Return Value

Photo data authorization status for this application. For the constants returned, see [ALAuthorizationStatus](../alauthorizationstatus.md).

<a id="Discussion"></a>

## Discussion

This method does not prompt the user for access.

You can use it to detect restricted access and simply hide UI instead of prompting for access.
