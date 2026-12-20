> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/duration/timeformatstyle/init(pattern:locale:)

# init(pattern:locale:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 16.0+ · iPadOS 16.0+ · Mac Catalyst 16.0+ · macOS 13.0+ · tvOS 16.0+ · visionOS 1.0+ · watchOS 9.0+

Creates a time format style using the provided pattern and optional locale.

## Declaration

```swift
init(pattern: Duration.TimeFormatStyle.Pattern, locale: Locale = .autoupdatingCurrent)
```

## Parameters

- `pattern`: A `Pattern` that specifies the units to include in the displayed string and the behavior of the units.
- `locale`: The `Locale` used to create the string representation of the duration. This parameter defaults to [autoupdatingCurrent](https://developer.apple.com/documentation/foundation/locale/autoupdatingcurrent).

## See Also

### Creating a time format style

- [time(pattern:)](https://developer.apple.com/documentation/foundation/formatstyle/time%28pattern:%29): Returns a style for formatting a duration using a provided pattern.
- [Duration.TimeFormatStyle.Pattern](pattern-swift.struct.md): The units — including hours, minutes, or seconds — and the configuration of those units, used to format a duration.
