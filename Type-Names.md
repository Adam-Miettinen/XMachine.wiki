## XNamer

## The [XName] attribute

The `[XName]` attribute is provided as a markup option to override the default mapping of types to element names. It can be applied to types and to properties. The default `XName` used by XMachine will be replaced by the one specified in the attribute's constructor's `name` parameter.

XMachine will also recognize two of the existing ways to override names in .NET: `[XmlType]` and `[XmlAttribute]`.

## The [XIgnore] attribute

Just as you can use `[XmlIgnore]` to ask XMachine to ignore a property on a type, you can use `[XIgnore]` to ask XMachine to ignore a type, a member, a method, or even an assembly. Anything tagged with `[XIgnore]` won't be serialized, deserialized or scanned for types.