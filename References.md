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
MyReferenceType[] objects = new MyReferenceType[] { obj, obj, obj };

XDomain.Global.WriteToElements(objects, "MyFile.xml");
```

This produces XML of:

```xml
<?xml version="1.0" encoding="utf-8"?>
<XML>
    <MyReferenceType>
        <Name>ReferenceObject</Name>
    </MyReferenceType>
    <MyReferenceType>ReferenceObject</MyReferenceType>
    <MyReferenceType>ReferenceObject</MyReferenceType>
</XML>
```

And the original collection of duplicate objects can be read back as so:

```csharp
MyReferenceType[] objects = XDomain.Global
    .ReadElementsFrom<MyReferenceType>("MyFile.xml").ToArray();
```

### Local Identifiers

An identifier registered with `XComponents.AddIdentifier` will be used by every `IXReader` and `IXWriter` in the application domain. To register an identifier for a single read or write operation, call:

```csharp
IXReader reader = XDomain.Global.GetReader();
reader.AddIdentifier((MyReferenceType x) => x.Name);
```

```csharp
IXWriter writer = XDomain.Global.GetWriter();
writer.AddIdentifier((MyReferenceType x) => x.Name);
```

## Contextual Objects

XMachine also supports reading and writing with references to _contextual objects_, objects that exist in memory rather than in the XML document. You can provide contextual objects to `IXReader` and `IXWriter` before any read or write operation.

When you write with contextual objects, any reference to a contextual object will be recorded as a reference ID instead of serializing the full object.

```csharp
IXWriter writer = XDomain.Global.GetWriter();
foreach (MyReferenceType contextualObject in myContextualObjects)
{
    writer.Submit(contextualObject);
}
writer.WriteToElements(myObjectsToSerialize, "MyFile.xml");
```

You must then provide the same collection of contextual objects to the `IXReader` when you deserialize the objects.

```csharp
IXReader reader = XDomain.Global.GetReader();
foreach (MyReferenceType contextualObject in myContextualObjects)
{
    reader.Submit(contextualObject);
}
IEnumerable<object> myDeserializedObjects = reader.ReadFromElements("MyFile.xml");
```