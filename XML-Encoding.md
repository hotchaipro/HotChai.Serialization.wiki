Serialize.NET supports reading and writing XML content using the **XmlObjectReader** and **XmlObjectWriter** classes, respectively.

## Limitations

The XML format output by **XmlObjectWriter** is valid XML, however, **XmlObjectReader** cannot read any arbitrary XML document per the following limitations:

* XmlObjectReader only supports the element names output by XmlObjectWriter.
