The Serialize.NET library can be used either via Nuget or as a Visual Studio shared project.

# Nuget Package

The Serialize.NET library is available as a [Nuget package](https://www.nuget.org/packages/HotChai.Serialization/). All of the supported encodings are conveniently included in this package as a single dynamic link library.

# Shared Project

The Serialize.NET library can also be used as a Visual Studio shared project.

The advantage of this approach is that you don't add another binary to your project, and you can selectively include only the encodings that you require.

Add the **HotChai.Serialization.Core** shared project and each of the appropriate <b>HotChai.Serialization.*</b> project(s) that you require for the encodings used in your project.