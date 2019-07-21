## Identifiers

The user can enable object references for any type by providing XMachine with a delegate that gives each instance of that type a unique `string` ID. For a type `MyReferenceType`:

```csharp
public class MyReferenceType
{
    public string Name { get; set; }
}
```

You can enable references by calling:

```csharp
XComponents.AddIdentifier((MyReferenceType x) => x.Name);
```

Then XMachine will no longer write duplicate instances of `MyReferenceType` if they share the same `Name` property. Instead, only the string ID will be written to XML.

```csharp
MyReferenceType obj = new MyReferenceType()
{
   Name = "ReferenceObject"
};

XmlTools.WriteToElements(new MyReferenceType[] { obj, obj, obj }, "MyFile.xml");
```

This produces XML of:

```xml
<?xml version="1.0" encoding="utf-8"?>
<xml>
    <MyReferenceType>
        <Name>ReferenceObject</Name>
    </MyReferenceType>
    <MyReferenceType>ReferenceObject</MyReferenceType>
    <MyReferenceType>ReferenceObject</MyReferenceType>
</xml>
```

And the original collection of duplicate objects can be read back by calling:

```csharp
MyReferenceType[] objects = XmlTools
    .ReadElementsFrom<MyReferenceType>("MyFile.xml").ToArray();
```

### Local Identifiers

An identifier registered with `XComponents.AddIdentifier` will be used by every `IXReader` and `IXWriter` and in every `XDomain`. To register an identifier for a single read or write operation, call:

```csharp
IXReader reader = XmlTools.ReadWith((MyReferenceType x) => x.Name);
```

```csharp
IXWriter writer = XmlTools.WriteWith((MyReferenceType x) => x.Name);
```

## Contextual Objects

XMachine also supports reading and writing with references to _contextual objects_, objects that exist in memory rather than in the XML document. You can provide contextual objects to `IXReader` and `IXWriter` before any read or write operation.

When you write with contextual objects, any reference to a contextual object will be recorded as a reference ID instead of serializing the full object.

```csharp
XmlTools.WriteWith((MyReferenceType x) => x.Name, myContextualObjects)
    .WriteToElements(myObjectsToSerialize, "MyFile.xml");
```

You must then provide the same collection when you deserialize the objects.

```csharp
IEnumerable<object> myDeserializedObjects = XmlTools
    .ReadWith((MyReferenceType x) => x.Name, myContextualObjects)
    .ReadFromElements("MyFile.xml");
```