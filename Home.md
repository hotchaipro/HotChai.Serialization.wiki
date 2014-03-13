Serialize.NET provides a simple .NET interface to serialize and deserialize objects using a variety of formats.

## Features

* Simple and effective support for backward compatibility when adding new serialized object members.
* Supports a variety of serialization formats, including JSON, XML, Bencode, and PBON, with a single API.
* Available as a Portable Class Library, so it can be used with Mono, Xamarin.iOS, and Xamarin.Android as a cross-platform solution.
* Supports transmitting objects between platforms (regardless of processor endianness, for example).
* Supports inspection of the underlying byte stream, which enables scenarios such as digital signing.
* Suitable for extending into higher-level abstractions, for example, a messaging protocol.

## Documentation

* [[The IObjectWriter Interface]] - Writes serialized objects.
* [[The IObjectReader Interface]] - Reads serialized objects.
* [[Syntax Extensions]] - Extensions for less verbose serialization code.
* [[Simple Example]] - A complete example of serializing and deserializing a simple object.
* [[Complex Example]] - A more complex example.
* [[Supported Formats]] - Supported serialization formats.
* [[JSON Encoding]] - JSON encoding details
* [[XML Encoding]] - XML encoding details
* [[Bencoding]] - Bencode details
* [[PBON Encoding]] - PBON encoding details
* [[Extending IObjectReader]] - Creating a new object reader
* [[Extending IObjectWriter]] - Creating a new object writer