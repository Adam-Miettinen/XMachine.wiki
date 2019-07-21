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
XComponents.Identify((MyReferenceType x) => x.Name);
```

Then, XMachine will no longer write duplicate instances of `MyReferenceType` if they have the same ID, and IDs will be assigned from the `Name` property.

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

### Local Identifiers

An identifier registered with `XComponents.Identify` will be used by every `IXReader` and `IXWriter` in every `XDomain`. To register an identifier for a single read or write operation, use the `ReadWith` and `WriteWith` extension methods:

```csharp
XmlTools.WriteWith((MyReferenceType x) => x.Name)
    .WriteToElements(objectsToSerialize, "MyFile.xml");
```

```csharp
IEnumerable<object> deserializedObjects = XmlTools
    .ReadWith((MyReferenceType x) => x.Name)
    .ReadElementsFrom("MyFile.xml");
```

## Contextual Objects

XMachine also supports reading and writing with references to _contextual objects_, objects that exist in memory rather than in the XML document. You can provide contextual objects to `IXReader` and `IXWriter` before any read or write operation.

When you write with contextual objects, any reference to a contextual object will be recorded as a reference ID instead of serializing the full object.

```csharp
XmlTools.WriteWith((MyReferenceType x) => x.Name, myContextualObjects)
    .WriteToElements(objectsToSerialize, "MyFile.xml");
```

You must then provide the same collection when you deserialize the objects.

```csharp
IEnumerable<object> deserializedObjects = XmlTools
    .ReadWith((MyReferenceType x) => x.Name, myContextualObjects)
    .ReadFromElements("MyFile.xml");
```