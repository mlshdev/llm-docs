> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/expressiblebynilliteral

# ExpressibleByNilLiteral

**Framework:** Swift  
**Kind:** Protocol  
**Availability:** iOS 8.0+ · iPadOS 8.0+ · Mac Catalyst 13.0+ · macOS 10.10+ · tvOS 9.0+ · visionOS 1.0+ · watchOS 2.0+

A type that can be initialized using the nil literal, `nil`.

## Declaration

```swift
protocol ExpressibleByNilLiteral : ~Copyable, ~Escapable
```

<a id="overview"></a>

## Overview

`nil` has a specific meaning in Swift—the absence of a value. Only the `Optional` type conforms to `ExpressibleByNilLiteral`. `ExpressibleByNilLiteral` conformance for types that use `nil` for other purposes is discouraged.

## Topics

### Initializers

- [init(nilLiteral:)](expressiblebynilliteral/init%28nilliteral_%29.md): Creates an instance initialized with `nil`.

## Relationships

### Inherited By

- [CxxOptional](https://developer.apple.com/documentation/cxx/cxxoptional)

### Conforming Types

- [Optional](optional.md)

## See Also

### Value Literals

- [ExpressibleByIntegerLiteral](expressiblebyintegerliteral.md): A type that can be initialized with an integer literal.
- [ExpressibleByFloatLiteral](expressiblebyfloatliteral.md): A type that can be initialized with a floating-point literal.
- [ExpressibleByBooleanLiteral](expressiblebybooleanliteral.md): A type that can be initialized with the Boolean literals `true` and `false`.
- [StaticBigInt](staticbigint.md): An immutable arbitrary-precision signed integer.
