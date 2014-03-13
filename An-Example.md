## An Example

Given the following class

```csharp
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}
```

Here's how we could serialize it to a stream:

```csharp
void SerializePerson(Person person, Stream stream)
{
    IObjectWriter writer = new JsonObjectWriter(stream);
    if (writer.WriteStartObject(person))
    {
        writer.WriteMember(1, person.Name);
        writer.WriteMember(2, person.Age);
        writer.WriteEndObject();
    }
}
```

And here's how we can read it back:

```csharp
Person DeserializePerson(Stream stream)
{
    IObjectReader reader = new JsonObjectReader(stream);

    Person person = null;
    if (reader.ReadStartObject())
    {
        person = new Person();

        while (reader.ReadNextMemberKey())
        {
            if (memberKey == 1)
            {
                `person.Name= reader.ReadValueAsString(250);
            }
            else if (memberKey == 2)
            {
                person.Age = reader.ReadValueAsInt32();
            }
        }
        reader.ReadEndObject();
    }
}
```

Note that new members can be added without breaking compatibility with older code that doesn't explicitly handle them.

Serialize.NET currently supports the following serialization formats (in order of efficiency):

* [PBON](http://pbon.info) (PortableBinaryObjectReader/PortableBinaryObjectWriter)
* [Bencode](http://en.wikipedia.org/wiki/Bencode) (BencodingObjectReader/BencodingObjectWriter)
* [JSON](http://json.org) (JsonObjectReader/JsonObjectWriter)
* [XML](http://en.wikipedia.org/wiki/XML) (XmlObjectReader/XmlObjectWriter)

The same serialization code works with all of these formats. Just choose the implementation of IObjectReader/IObjectWriter you prefer.

This allows you to, for example, use a human-readable format like JSON during testing and switch to a more efficient binary format like PBON in production.