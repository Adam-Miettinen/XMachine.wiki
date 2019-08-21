## XNamer

Implementations of the abstract `XNamer` class are responsible for resolving `XElement` objects to `Type` objects and indexing them each by a unique `XName`. You must provide an `XNamer` to an `XDomain` when it is instantiated, or else it will use `DefaultXNamer` with the default constructor.

The `DefaultXNamer` implementation can be customized to some extent. Its constructor allows you to choose whether to prefix short type names (like `List` or `Exception`) with its declaring type, its namespace, and/or its assembly name. The default behaviour is to use only the declaring type, meaning that a non-nested class named `MyClass` would have an element name of `<MyClass>`, while the class `MyNestedClass` nested in `MyClass` would have an element name of `<MyClass.MyNestedClass>`.

To include namespaces as well, specify an `XNamer` when constructing your `XDomain` instance.

```csharp
XDomain.Global = new XDomain(new DefaultXNamer(
    includeDeclaring: true,
    includeNamespace: true,
    includeAssembly: false));
```

You can override the element name for a specific type by using `XNamer`'s indexer, which accepts a `Type` object as the index and an `XName` as a value.

```csharp
XDomain.Global.Namer[typeof(MyType)] = "MyTypeName";
XDomain.Global.Namer[typeof(MyOtherType)] = "MyOtherTypeName";
```

### The [XName] attribute

As an alternative to customizing `XNamer` at runtime, the `[XName]` attribute is provided as a markup option to override the default mapping of types to element names. It can be applied to types and to properties. The default `XName` used by XMachine will be replaced by the one specified in the attribute. You can also use the existing XML attributes: `[XmlType]` lets you override the name of a type, while `[XmlAttribute]` and `[XmlElement]` let you override the name of a property.