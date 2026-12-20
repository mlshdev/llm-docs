> Snapshot-pinned source payload for Apple Swift snapshot-a337880801c0; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swift/manual-memory-management

# Manual Memory Management

**Framework:** Swift  
**Kind:** API Collection

Allocate and manage memory manually.

## Topics

### First Steps

- [Calling Functions With Pointer Parameters](calling-functions-with-pointer-parameters.md): Use implicit pointer casting or bridging when calling functions that takes pointers as parameters.

### Safe Memory Access

- [Span](span.md): `Span<Element>` represents a contiguous region of memory which contains initialized instances of `Element`.
- [RawSpan](rawspan.md): `RawSpan` represents a contiguous region of memory which contains initialized bytes.
- [OutputSpan](outputspan.md): `OutputSpan` is a reference to a contiguous region of memory that starts with some number of initialized `Element` instances followed by uninitialized memory. It provides operations to access the items it stores, as well as to add new elements and to remove existing ones.
- [OutputRawSpan](outputrawspan.md): `OutputRawSpan` is a reference to a contiguous region of memory which starts with some number of initialized bytes, followed by uninitialized memory. It provides operations to access the bytes it stores, as well as to append and to remove bytes.
- [UTF8Span](utf8span.md): A borrowed view into contiguous memory that contains validly-encoded UTF-8 code units.
- [MutableSpan](mutablespan.md): `MutableSpan<Element>` represents a contiguous region of memory which contains initialized instances of `Element`.
- [MutableRawSpan](mutablerawspan.md): `MutableRawSpan` represents a contiguous region of memory which contains initialized bytes.

### Safe Access to Raw Bytes

- [FullyInhabited](fullyinhabited.md): A protocol for types whose memory can safely be written as or read from raw bytes.
- [ConvertibleFromBytes](convertiblefrombytes.md): A protocol for types whose memory can safely be populated from raw bytes, resulting in a valid instance.
- [ConvertibleToBytes](convertibletobytes.md): A protocol for types whose memory can safely be read as individual raw bytes.
- [ByteOrder](byteorder.md): A byte ordering in memory.
- [bitCast(\_:to:)](bitcast%28__to_%29.md): Returns the bits of the given instance, interpreted as having the specified type.

### Typed Pointers

Use typed pointers and buffers to access memory as instances of a specific type.

- [UnsafePointer](unsafepointer.md): A pointer for accessing data of a specific type.
- [UnsafeMutablePointer](unsafemutablepointer.md): A pointer for accessing and manipulating data of a specific type.
- [UnsafeBufferPointer](unsafebufferpointer.md): A nonowning collection interface to a buffer of elements stored contiguously in memory.
- [UnsafeMutableBufferPointer](unsafemutablebufferpointer.md): A nonowning collection interface to a buffer of mutable elements stored contiguously in memory.

### Raw Pointers

Use raw pointers and buffers to access memory for loading and storing as raw bytes.

- [UnsafeRawPointer](unsaferawpointer.md): A raw pointer for accessing untyped data.
- [UnsafeMutableRawPointer](unsafemutablerawpointer.md): A raw pointer for accessing and manipulating untyped data.
- [UnsafeRawBufferPointer](unsaferawbufferpointer.md): A nonowning collection interface to the bytes in a region of memory.
- [UnsafeMutableRawBufferPointer](unsafemutablerawbufferpointer.md): A mutable nonowning collection interface to the bytes in a region of memory.

### Memory Access

- [withUnsafePointer(to:\_:)](withunsafepointer%28to___%29-9fjn6.md): Invokes the given closure with a pointer to the given argument.
- [withUnsafePointer(to:\_:)](withunsafepointer%28to___%29-35wrn.md): Invokes the given closure with a pointer to the given argument.
- [withUnsafeMutablePointer(to:\_:)](withunsafemutablepointer%28to___%29.md): Calls the given closure with a mutable pointer to the given argument.
- [withUnsafeBytes(of:\_:)](withunsafebytes%28of___%29-3ywhh.md): Invokes the given closure with a buffer pointer covering the raw bytes of the given argument.
- [withUnsafeBytes(of:\_:)](withunsafebytes%28of___%29-5gesg.md): Invokes the given closure with a buffer pointer covering the raw bytes of the given argument.
- [withUnsafeMutableBytes(of:\_:)](withunsafemutablebytes%28of___%29.md): Invokes the given closure with a mutable buffer pointer covering the raw bytes of the given argument.
- [withTemporaryAllocation(byteCount:alignment:\_:)](withtemporaryallocation%28bytecount_alignment___%29.md): Provides scoped access to an output raw span with the specified byte count and alignment.
- [withTemporaryAllocation(of:capacity:\_:)](withtemporaryallocation%28of_capacity___%29.md): Provides scoped access to an output span of the specified type and capacity.
- [withUnsafeTemporaryAllocation(of:capacity:\_:)](withunsafetemporaryallocation%28of_capacity___%29.md): Provides scoped access to a buffer pointer to memory of the specified type and with the specified capacity.
- [withUnsafeTemporaryAllocation(byteCount:alignment:\_:)](withunsafetemporaryallocation%28bytecount_alignment___%29.md): Provides scoped access to a raw buffer pointer with the specified byte count and alignment.
- [swap(\_:\_:)](swap%28____%29.md): Exchanges the values of the two arguments.
- [exchange(\_:with:)](exchange%28__with_%29.md): Replaces the value of a mutable value with the supplied new value, returning the original.

### Memory Layout

- [MemoryLayout](memorylayout.md): The memory layout of a type, describing its size, stride, and alignment.

### Heap Storage

- [UniqueArray](uniquearray.md): A dynamically self-resizing, heap allocated, noncopyable array of potentially noncopyable elements.
- [UniqueBox](uniquebox.md): A smart pointer type that uniquely owns an instance of `Value` on the heap.

### Reference Counting

- [Unmanaged](unmanaged.md): A type for propagating an unmanaged object reference.
- [withExtendedLifetime(\_:\_:)](withextendedlifetime%28____%29-4mmpv.md): Evaluates a closure while ensuring that the given instance is not destroyed before the closure returns.
- [withExtendedLifetime(\_:\_:)](withextendedlifetime%28____%29-59dz3.md): Evaluates a closure while ensuring that the given instance is not destroyed before the closure returns.
- [extendLifetime(\_:)](extendlifetime%28__%29.md): Extends the lifetime of the given instance.

## See Also

### Programming tasks

- [Input and Output](input-and-output.md): Print values to the console, read from and write to text streams, and use command line arguments.
- [Debugging and Reflection](debugging-and-reflection.md): Fortify your code with runtime checks, and examine your values’ runtime representation.
- [Macros](macros.md): Generate boilerplate code and perform other compile-time operations.
- [Concurrency](concurrency.md): Perform asynchronous and parallel operations.
- [Key-Path Expressions](key-path-expressions.md): Use key-path expressions to access properties dynamically.
- [Type Casting and Existential Types](type-casting-and-existential-types.md): Perform casts between types or represent values of any type.
- [C Interoperability](c-interoperability.md): Use imported C types or call C variadic functions.
- [Operator Declarations](operator-declarations.md): Work with prefix, postfix, and infix operators.
