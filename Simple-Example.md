Given the following class:

```csharp
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}
```

Here's how we can serialize it to a JSON stream:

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
                person.Name = reader.ReadValueAsString(250);
            }
            else if (memberKey == 2)
            {
                person.Age = reader.ReadValueAsInt32();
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