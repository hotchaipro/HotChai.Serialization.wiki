Serialize.NET provides a simple .NET interface to serialize and deserialize objects using a variety of wire formats.

It is available as a Portable Class Library, so it can be used with Mono, Xamarin.iOS, and Xamarin.Android as a cross-platform solution.

It supports transmitting objects between platforms (regardless of processor endianness, for example).

The library API is intentionally primitive and is suitable for extending into higher-level abstractions, for example, a messaging protocol.

The API supports inspection of the underlying byte stream, which enables scenarios such as digital signing.

For more information:

* [[The IObjectWriter Interface]] - This interface supports writing serialized objects.
* [[The IObjectReader Interface]] - This interface supports reading serialized objects.
* [[An Example]] - A complete example of serializing and deserializing a simple object.