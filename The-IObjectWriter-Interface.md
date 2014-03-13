The IObjectWriter interface supports writing(or serializing) objects in a format that can be later read by IObjectReader.

## Writing an object

To write a null object, call the WriteNullValue() method:

`if (obj == null) { writer.WriteNullValue(); }`

Otherwise, call the WriteStartObject() method:

`writer.WriteStartObject();`

Write each member key and value:

```csharp
writer.WriteStartMember(1);
writer.WriteValue("Hello, World!");
writer.WriteEndMember();
```

> Note that member keys are of type int in order to optimize the size of the serialized structures. However, it is possible to create a simple mapping of Strings to and from Int32 values using the .NET Dictionary class should you wish.

And finally, write the end of the object:

`writer.WriteEndObject();`

Here's the complete example:

```csharp
if (obj == null)
{
    writer.WriteNullValue();
}
else
{
    writer.WriteStartObject();

    writer.WriteStartMember(1);
    writer.WriteValue("Hello, World!");
    writer.WriteEndMember();

    writer.WriteEndObject();
}
```

## Writing primitive values

The WriteValue method supports the following primitive value types:

* Boolean
* Int32 / UInt32
* Int64 / UInt64
* Single
* Double
* Byte\[\]
* String

## Writing arrays

Arrays can contain primitive value types as well as nested objects or arrays.

> Note that an array cannot be a top-level object. This ensures that all serialized objects can be extended with new members without breaking backward compatibility.

To write a null array, call the **WriteNullValue** method:

`if (array == null) { writer.WriteNullValue(); }`

Otherwise, call the **WriteStartArray** method:

`writer.WriteStartArray();`

Write each array value:

```csharp
foreach (var value in array)
{
    writer.WriteValue(value);
}
```

And finally, call WriteEndArray:

`writer.WriteEndArray();`

Here's the entire example:

```csharp
if (array == null)
{
    writer.WriteNullValue();
}
else
{
    writer.WriteStartArray();

    foreach (var value in array)
    {
        writer.WriteValue(value);
    }

    writer.WriteEndArray();
}
```

## Writing nested objects

IObjectWriter supports arbitrarily nested objects both as member values and array values.

Just use the same pattern as writing a top-level object.

That's it!