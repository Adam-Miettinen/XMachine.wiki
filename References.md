## Identifiers

Below is a simple example of how to write, then read, a type `MyReferenceType` to XML with object references enabled.

```csharp
public class MyReferenceType
{
    public string Name { get; set; }
}
```

To enable references, provide XMachine with a delegate that instructs it how to write a `MyReferenceType` instance to a unique `string` value.

```csharp
XComponents.AddIdentifier((MyReferenceType x) => x.Name);
```

Written XML will no longer duplicate instances of `MyReferenceType` if they share the same `Name` property.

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
MyReferenceType[] objects = XDomain.Global.ReadElementsFrom<MyReferenceType>("MyFile.xml").ToArray();
```

## Contextual Objects

XMachine also supports reading and writing with references to _contextual objects_, objects that exist in memory rather than in the XML document.