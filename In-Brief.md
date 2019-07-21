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

## XDomain

Behind the scenes, all of these static methods are making calls to an instance of `XDomain`. An `XDomain` is an object that maintains a mapping between XML element names, object types, and components that describe how to serialize those types.

In most situations, unless you want to serialize the same objects in very different ways, you can make do with a single instance of `XDomain`. A global instance can be accessed at `XDomain.Global` and is initialized the first time you access one of XMachine's methods.

## XType&lt;T&gt;

## XWriter and XReader