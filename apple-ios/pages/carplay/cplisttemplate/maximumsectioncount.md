> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-9082c97cb632; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/carplay/cplisttemplate/maximumsectioncount

# maximumSectionCount (Swift)

**Framework:** CarPlay  
**Kind:** Type Property  
**Availability:** iOS 14.0+ · iPadOS 14.0+ · Mac Catalyst 14.0+

The maximum number of sections the template can display.

## Declaration

```swift
class var maximumSectionCount: Int { get }
```

## Mentioned In

- [Creating a list-based interface for your CarPlay app](../creating-a-list-based-interface-for-your-carplay-app.md)

<a id="discussion"></a>

## Discussion

When building your content, use this value to determine the maximum number of sections to create. A vehicle can provide a specific value for this property to accommodate any user interface limits. Determine if vehicle-specific limits are in place using the [limitedUserInterfaces](../cpsessionconfiguration/limiteduserinterfaces.md) property of [CPSessionConfiguration](../cpsessionconfiguration.md).

## See Also

### Getting the configuration limits

- [maximumItemCount](maximumitemcount.md): The maximum number of items, across all sections, that the template can display.
- [maximumGridButtonImageSize](maximumgridbuttonimagesize.md): The expected image size for any grid buttons you add to the header.
- [maximumHeaderGridButtonCount](maximumheadergridbuttoncount.md): The maximum number of grid buttons you can display in the header.

# maximumSectionCount (Objective-C)

**Framework:** CarPlay  
**Kind:** Type Property  
**Availability:** iOS 14.0+ · iPadOS 14.0+ · Mac Catalyst 14.0+

The maximum number of sections the template can display.

## Declaration

```objectivec
@property (class, nonatomic, readonly) NSUInteger maximumSectionCount;
```

## Mentioned In

- [Creating a list-based interface for your CarPlay app](../creating-a-list-based-interface-for-your-carplay-app.md)

<a id="discussion"></a>

## Discussion

When building your content, use this value to determine the maximum number of sections to create. A vehicle can provide a specific value for this property to accommodate any user interface limits. Determine if vehicle-specific limits are in place using the [limitedUserInterfaces](../cpsessionconfiguration/limiteduserinterfaces.md) property of [CPSessionConfiguration](../cpsessionconfiguration.md).

## See Also

### Getting the configuration limits

- [maximumItemCount](maximumitemcount.md): The maximum number of items, across all sections, that the template can display.
- [maximumGridButtonImageSize](maximumgridbuttonimagesize.md): The expected image size for any grid buttons you add to the header.
- [maximumHeaderGridButtonCount](maximumheadergridbuttoncount.md): The maximum number of grid buttons you can display in the header.
