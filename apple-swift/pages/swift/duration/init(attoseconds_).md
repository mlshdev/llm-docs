> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/duration/init(attoseconds:)

# init(attoseconds:)

**Framework:** Swift  
**Kind:** Initializer  
**Availability:** iOS 18.0+ · iPadOS 18.0+ · Mac Catalyst 18.0+ · macOS 15.0+ · tvOS 18.0+ · visionOS 2.0+ · watchOS 11.0+

Construct a `Duration` from the given number of attoseconds.

## Declaration

```swift
init(attoseconds: Int128)
```

## Parameters

- `attoseconds`: The total duration expressed in attoseconds.

<a id="discussion"></a>

## Discussion

This directly constructs a `Duration` from the given number of attoseconds.

```swift
let d = Duration(attoseconds: 1_000_000_000_000_000_000)
print(d) // 1.0 seconds
```

## See Also

### Creating a duration

- [init(secondsComponent:attosecondsComponent:)](init%28secondscomponent_attosecondscomponent_%29.md): Construct a `Duration` by adding attoseconds to a seconds value.
- [seconds(\_:)](seconds%28__%29-311cx.md): Construct a `Duration` given a number of seconds represented as a `BinaryInteger`.
- [seconds(\_:)](seconds%28__%29-5ifzr.md): Construct a `Duration` given a number of seconds represented as a `Double` by converting the value into the closest attosecond scale value.
- [milliseconds(\_:)](milliseconds%28__%29-1w328.md): Construct a `Duration` given a number of milliseconds represented as a `BinaryInteger`.
- [milliseconds(\_:)](milliseconds%28__%29-7ledy.md): Construct a `Duration` given a number of seconds milliseconds as a `Double` by converting the value into the closest attosecond scale value.
- [microseconds(\_:)](microseconds%28__%29-1zzcc.md): Construct a `Duration` given a number of seconds microseconds as a `Double` by converting the value into the closest attosecond scale value.
- [microseconds(\_:)](microseconds%28__%29-2majo.md): Construct a `Duration` given a number of microseconds represented as a `BinaryInteger`.
- [nanoseconds(\_:)](nanoseconds%28__%29-8nsaz.md): Construct a `Duration` given a number of nanoseconds represented as a `BinaryInteger`.
- [nanoseconds(\_:)](nanoseconds%28__%29-1cg32.md): Construct a `Duration` given a number of nanoseconds as a `Double` by converting the value into the closest attosecond scale value.
