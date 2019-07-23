Most of the features of XMachine can be accessed through the static methods available in `XmlTools`. For example, to write an object of type `MyType` to `MyFile.xml`.

```csharp
XmlTools.WriteTo(new MyType(), "MyFile.xml");
```

And to read that object back into memory:

```csharp
MyType obj = XmlTools.ReadFrom<MyType>("MyFile.xml");
```

You don't need to provide the generic argument; doing so just performs a cast. This also works:

```csharp
MyType obj = (MyType)XmlTools.ReadFrom("MyFile.xml");
```

You can read and write collections of objects as the child elements of a file's root element with:

```csharp
IEnumerable<MyType> myCollectionOfObjects;

XmlTools.WriteToElements(myCollectionOfObjects, "MyFile.xml");

myCollectionOfObjects = XmlTools.ReadElementsFrom<MyType>("MyFile.xml");
```

## XDomain

Behind the scenes, all of these static methods are making calls to an instance of `XDomain`. An `XDomain` is an object that maintains a mapping between XML element names, object types, and [components](Components) that describe how to serialize those types.

In most situations, unless you want to serialize the same objects in very different ways, you can make do with a single instance of `XDomain`. A global instance can be accessed at `XDomain.Global` and is initialized the first time you access one of XMachine's methods.

## XType&lt;T&gt;

An `XType<T>` is an object that describes how to serialize an object of type `T`. You can obtain an `XType<T>` object by calling `Reflect<T>()` on an instance of `XDomain`. Each instance of `XType<T>` uniquely describes the type `T` within the `XDomain` to which it belongs; if two `XType<T>` objects have the same `T` and the same `Domain` property, they are the same instance.

Once reflected, the `XType<T>` is [assigned an element name](Type-Names) accessible by its readonly `Name` property. That name will also be unique within its `XDomain`.

The rest of the functionality of `XType<T>` is handled by its components. These are accessible directly through `XType<T>.Component<ComponentType>()` or through a number of extension methods described elsewhere.

## XWriter and XReader

The `XReader` object represents a single XML read operation, and `XWriter` represents a single XML write operation. A read option would be something like a call to `XmlTools.Read("MyFile.xml")`. Behind this static method, the file contents are read as XML, the global `XDomain` object is asked to generate a new `XReader`, and the `XReader` deserializes the XML into objects via method calls to `XDomain` and various components.

Extension methods exist for all the default functionality of `XWriter` and `XReader`, so most users will never have to interact with these objects directly.