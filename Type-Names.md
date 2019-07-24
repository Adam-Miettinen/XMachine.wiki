## XNamer

Implementations of the abstract `XNamer` class are responsible for resolving `XElement` objects to `Type` objects and indexing them each by a unique `XName`. You must provide an `XNamer` to an `XDomain` when it is instantiated, or else it will use `DefaultXNamer` with the default constructor.

The `DefaultXNamer` implementation can be customized to some extent. Its constructor allows you to choose whether to prefix short type names (like `List` or `Exception`) with the namespace and/or assembly name. To override the `XName` for a specific type, you can use its indexer.

The following example initializes `XDomain.Global` with a a new, customized `DefaultXNamer`.

```csharp
XNamer namer = new DefaultXNamer(includeNamespace: true);
namer[typeof(MyType)] = "MyTypeName";
namer[typeof(MyOtherType)] = "MyOtherTypeName";
XDomain.Global = new XDomain(namer);
```

### The [XName] attribute

As an alternative to customizing `XNamer` at runtime, the `[XName]` attribute is provided as a markup option to override the default mapping of types to element names. It can be applied to types and to properties. The default `XName` used by XMachine will be replaced by the one specified in the attribute's constructor's `name` parameter.

XMachine will also recognize two of the existing ways to override names in .NET: `[XmlType]` and `[XmlAttribute]`.

### The [XIgnore] attribute

Just as you can use `[XmlIgnore]` to ask XMachine to ignore a property on a type, you can use `[XIgnore]` to ask XMachine to ignore a type, a member, a method, or even an assembly. Anything tagged with `[XIgnore]` won't be serialized, deserialized or scanned for types.