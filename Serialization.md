# Contents
* [Names](#Names)
* [Constructors](#Constructors)
* [Properties](#Properties)
* [Collections](#Collections)
* [Special Types](#Special-Types)

## Names

## Constructors



## Properties

The accessible properties of all objects will be automatically serialized and deserialized. For an object of type `MyType`:

```csharp
public class MyType
{
    public string Name { get; set; }
    public float Age { get; set; }
    public object Description { get; set; }
}
```

```csharp
XElement xml = XDomain.Global.Write(new MyType
{
    Name = "MyName",
    Age = 13.5,
    Description = "MyName is 13.5"
});
```

```xml
<MyType>
    <Name>MyName</Name>
    <Age>13.5</Age>
    <Description>
        <String>MyName is 13.5</String>
    </Description>
</MyType>
```

By default, only properties with public get and set methods are recognized by XMachine, but you can customize this behaviour via the `XAutoProperties` component. For example, to include all properties that have a public, protected internal or protected set accessor:

```csharp
XComponents.Component<XAutoProperties>().PropertiesIncluded = PropertyAccess.ProtectedSet;
```

### Adding Properties

New properties can be added to an `XType<T>` by providing a name, get accessor and set accessor. For example, to record `MyType.Age` in terms of months as well as years:

```csharp
XDomain.Global.Reflect<MyType>().AddProperty(
    name: "AgeMonths", 
    get: x => x.Age * 12, 
    set: (x, val) => x.Age = val / 12);
```

### Customizing Properties

You can customize individual types and individual properties through the `XProperties<T>` component on `XType<T>`, accessible via the `XType<T>.Properties()` extension method. For example, to hide the property `MyType.Age` from the serializer, call:

```csharp
XDomain.Global.Reflect<MyType>().Properties().Remove(x => x.Age);
```

Each property is represented by an `XProperty<TType, TProperty>` object that can be accessed via `XType<T>.Property(Expression<Func<TType, TProperty>>)`. This object exposes a pair of predicates that let you add conditions on when the property should be read or written. For example, to censor the `MyType.Name` property when `MyType.Age < 18`, you would call:

```csharp
XDomain.Global.Reflect<MyType>().Property(x => x.Name).WriteIf(x => x.Age >= 18);
```

## Collections

The contents of any type that implements `ICollection<T>` or `IList` will be automatically serialized and deserialized. By default, collection items are written as nested sub-elements, e.g. `<li>CollectionItem</li>`.

```csharp
XElement element = XDomain.Global.Write(new List<string>() { "One", "Two", "Three" });
```

Produces:

```xml
<List.-String->
    <li>One</li>
    <li>Two</li>
    <li>Three</li>
</List.-String->
```

You can customize the behaviour of a collection type using the `XCollection<,>` component. This component is accessed via `XType<TCollection>.Collection<TCollection, TItem>()`. For example, to change the `XName` for collection elements from `li` to `item`:

```csharp
XDomain.Global.Reflect<MyCollectionType>()
    .Collection<MyCollectionType, MyItemType>().ItemXName = "item";
```

To disable wrapping and treat a collection type as if it were tagged with `XmlElementAttribute`:

```csharp
XDomain.Global.Reflect<MyCollectionType>()
    .Collection<MyCollectionType, MyItemType>().ItemsAsElements = true;
```

## Special Types

XMachine comes with components for several common types to produce more readable XML.

* The built-in types, plus `Version`, `DateTime` and `BigInteger`
* Arrays of any type and dimension
* `enum` types
* `Tuple`
* `KeyValuePair<,>` writes as `<Key>KeyXML</Key><Value>ValueXML</Value>`
* `KeyValuePair<string,>` writes as `<KeyString>ValueXML</KeyString>`