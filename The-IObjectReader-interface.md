The IObjectReader interface supports reading (or deserializing) objects written with IObjectWriter.

## Object Structure

An object has an explicit start and end, with an 

To read an object, first call the ReadStartObject() method.

`if (reader.ReadStartObject()`

If it returns false, the object is `null`.

Otherwise, enumerate the object members using the ReadNextMemberKey() method.

`while (reader.ReadNextMemberKey())`

If it returns true, use the MemberKey property to determine which value to read.

`if (memberKey == 1) { reader.ReadValueAsInt32(); }`

Otherwise, read the end of the object.

`reader.ReadEndObject();`

Note that ReadNextMemberKey() will automatically skip member values that are not explicitly read.

This means that new members can be added (even with deeply nested values) without breaking backward compatibility with older code.

Here's the complete example:

```csharp
if (reader.ReadStartObject()
{
    while (reader.ReadNextMemberKey())
    {
        if (memberKey == 1) { reader.ReadValueAsInt32(); }
    }
    reader.ReadEndObject();
}
```
