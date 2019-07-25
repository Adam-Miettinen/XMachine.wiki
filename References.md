You can make your XML smaller and more readable by allowing large objects to be written as references. This means they will be fully serialized into XML only once: all other references to them will be shrunk down to another, more compact object (its ID).

To enable references, you must supply an `XIdentifier<TType, TId>` object that generates unique IDs of type `TId` for objects of your reference type `TType`. These can be constructed from any delegate of type `Func<TType, TId>`, where both `TType` and `TId` are reference types.

Writing with references is essential if the objects you are serializing contain circular references to each other. If those references can't be written in a simple form, the objects will keep trying to duplicate each other, writing an infinite tree of XML!

## Identifiers

For a type `MyReferenceType`:

```csharp
public class MyReferenceType
{
    public string Name { get; set; }
    public string Description { get; set; }
}
```

You can supply a delegate to act as an `XIdentifier<MyReferenceType, string>` by calling:

```csharp
XComponents.Identify((MyReferenceType x) => x.Name);
```

Once you make this call, XMachine will no longer write duplicate instances of `MyReferenceType` if they have the same ID, and IDs will be assigned from the `Name` property.

```csharp
MyReferenceType obj = new MyReferenceType()
{
   Name = "ReferenceObject",
   Description = "A lengthy description that I would rather not serialize more than once."
};

XmlTools.WriteToElements(
    new MyReferenceType[] { obj, obj, obj }, 
    "MyFile.xml");
```

This will produce XML of:

```xml
<?xml version="1.0" encoding="utf-8"?>
<xml>
    <MyReferenceType>
        <Name>ReferenceObject</Name>
        <Description>A lengthy description that I would rather not serialize more than once.</Description>
    </MyReferenceType>
    <MyReferenceType>ReferenceObject</MyReferenceType>
    <MyReferenceType>ReferenceObject</MyReferenceType>
</xml>
```

### Local Identifiers

An identifier registered with `XComponents.Identify` will be used by every `XReader` and `XWriter` in every `XDomain`. To register an identifier for a single read or write operation, use the `ReadWith` and `WriteWith` methods.

```csharp
XmlTools.WriteWith((MyReferenceType x) => x.Name)
    .WriteToElements(objectsToSerialize, "MyFile.xml");
```

```csharp
IEnumerable<object> deserializedObjects = XmlTools
    .ReadWith((MyReferenceType x) => x.Name)
    .ReadElementsFrom("MyFile.xml");
```

## Contextual objects

XMachine also supports reading and writing with references to _contextual objects_, objects that exist in memory rather than in the XML document. You can provide contextual objects to `XReader` and `XWriter` before any read or write operation.

When you write with contextual objects, any reference to a contextual object will be recorded as a reference ID instead of serializing the full object.

```csharp
XmlTools.WriteWith((MyReferenceType x) => x.Name, myContextualObjects)
    .WriteToElements(objectsToSerialize, "MyFile.xml");
```

You must then provide the same identifier and collection when you deserialize these objects.

```csharp
IEnumerable<object> deserializedObjects = XmlTools
    .ReadWith((MyReferenceType x) => x.Name, myContextualObjects)
    .ReadFromElements("MyFile.xml");
```