Given the following class:

```csharp
class Person
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

Here's how we can serialize it to a stream:

```csharp
void SerializePerson(Person person, Stream stream)
{
    IObjectWriter writer = new JsonObjectWriter(stream);

    if (person == null)
    {
        writer.WriteNullValue();
    }
    else
    {
        writer.WriteStartObject()

        writer.WriteMember(1, person.Id);
        writer.WriteMember(2, person.Name);

        writer.WriteEndObject();
    }

    writer.Flush();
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
            if (reader.MemberKey == 1)
            {
                person.Id = reader.ReadValueAsInt32();
            }
            else if (reader.MemberKey == 2)
            {
                person.Name = reader.ReadValueAsString(250);
            }
        }

        reader.ReadEndObject();
    }

    return person;
}
```

> Note that new members can be added without breaking compatibility with older code that doesn't explicitly handle them. No extra coding required!

To serialize the object a different format, choose a different implementation of IObjectReader/Writer. No need to modify your serialization code! (See [[Supported Formats]] for details.)

This allows you to, for example, use a human-readable format like [JSON](JSON Encoding) during testing and easily switch to a more efficient binary format like [PBON](PBON Encoding) in production.