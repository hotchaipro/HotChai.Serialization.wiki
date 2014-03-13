Serialize.NET is a small and efficient library for serializing basic .NET types.

# An Example

Here's how we could serialize the following class to a stream:

`class Person`
`{`
    `public string Name { get; set; }`
    `public int Age { get; set; }`
`}`

`void SerializePerson(Person person, Stream stream)`
`{`
    `IObjectWriter writer = new JsonObjectWriter(stream);`
    `if (writer.WriteStartObject(person))`
    `{`
        `writer.WriteMember(1, person.Name);`
        `writer.WriteMember(2, person.Age);`
        `writer.WriteEndObject();`
    `}`
`}`

And to read the object back from the stream:

`Person DeserializePerson(Stream stream)`
`{`
    `IObjectReader reader = new JsonObjectReader(stream);`

    `Person person = null;`
    `if (reader.ReadStartObject())`
    `{`
        `person = new Person();`

        `while (reader.ReadNextMemberKey())`
        `{`
            `if (memberKey == 1)`
            `{`
                `person.Name= reader.ReadValueAsString(250);`
            `}`
            `else if (memberKey == 2)`
            `{`
                `person.Age = reader.ReadValueAsInt32();`
            `}`
        `}`
        `reader.ReadEndObject();`
    `}`
`}`

Note that new members can be added without breaking compatibility with older code that doesn't explicitly handle them.
