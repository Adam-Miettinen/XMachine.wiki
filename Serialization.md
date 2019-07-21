# Contents
* [Names](#Names)
* [Constructors](#Constructors)
* [Properties](#Properties)
* [Collections](#Collections)
* [Special Types](#Special-Types)

## Names

## Constructors

By default, XMachine will use only a public parameterless constructor to instantiate objects read from XML. This restriction is customizable through the `XAutoConstructors` component. For example, to allow public, protected internal and internal constructors:

```csharp
XComponents.Component<XAutoConstructors>().AccessIncluded = ConstructorAccess.Internal;
```

You can also pass a constructor delegate to an `XType<T>` through the `XConstructor` component.

```csharp
XDomain.Global.Reflect<MyType>().Constructor(() => new MyType("anArgument", 42));
```

If you want to use constructors with parameters, see [Custom Serialization].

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
XmlTools.WriteTo(new MyType
{
    Name = "MyName",
    Age = 13.5,
    Description = "MyName is 13.5"
},
"MyFile.xml");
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

By default, only properties with public get and set methods are recognized by XMachine, but you can customize this behaviour via the `XAutoProperties` component. For example, to include all properties that have a public get accessor and a public, protected internal or protected set accessor:

```csharp
XComponents.Component<XAutoProperties>().PropertiesIncluded = PropertyAccess.ProtectedSet;
```

### Adding Properties

New properties can be added to an `XType<T>` by providing a name, get accessor and set accessor. For example, to record `MyType.Age` in months as well as years:

```csharp
XDomain.Global.Reflect<MyType>().AddProperty(
    name: "AgeMonths", 
    get: x => x.Age * 12, 
    set: (x, val) => x.Age = val / 12);
```

### Customizing Properties

You can customize individual types and properties through the `XProperties<T>` component on `XType<T>`, accessible via the `XType<T>.Properties()` extension method. For example, to hide the property `MyType.Age` from the serializer, call:

```csharp
XDomain.Global.Reflect<MyType>().Properties().Remove(x => x.Age);
```

Each property is represented by an `XProperty<T, TProperty>` object that can be accessed via `XType<T>.Property(Expression<Func<T, TProperty>>)`. This object exposes a predicate that let you add conditions on when the property should be written. For example, to censor the `MyType.Name` property when `MyType.Age < 18`, you would call:

```csharp
XDomain.Global.Reflect<MyType>().Property(x => x.Name).WriteIf = (x) => x.Age >= 18;
```

You can change whether properties are written as elements (the default), attributes, or inner element text either by using the traditional `[XmlAttribute]` and `[XmlText]` attributes, or by calling the `WriteAsAttribute()` and `WriteAsText()` methods.

```csharp
XDomain.Global.Reflect<MyType>().Property(x => x.Name).WriteAsAttribute();
```

## Collections

The contents of any array, `ICollection<T>` (including dictionaries), or `IList` will be automatically serialized and deserialized. By default, collection items are written as nested sub-elements, e.g. `<li>CollectionItem</li>`.

As an example, let's write three collection types:

```csharp
XmlTools.WriteToElements(new object[] 
{
    new List<string>() { "One", "Two" }),
    new int[] { 1, 2 }),
    new Dictionary<string, int>() { { "One", 1 }, { "Two", 2 } }
},
"MyFile.xml");
```

This operation would produce an XML file:

```xml
<xml>
    <List.-String->
        <li>One</li>
        <li>Two</li>
    </List.-String->

    <Array1.Int32>
        <li>1</li>
        <li>2</li>
    </Array1.Int32>

    <Dictionary.-String_Int32->
        <li>
            <Key>One</Key>
            <Value>1</Key>
        </li>
        <li>
            <Key>Two</Key>
            <Value>2</Key>
        </li>
    </Dictionary.-String_Int32->
</xml>
```

You can customize the behaviour of a collection type using the `XCollection<,>` component. This component is accessed via `XType<T>.Collection<T, TItem>()`. For example, to change the `XName` of collection elements from `li` to `item`:

```csharp
XDomain.Global.Reflect<MyCollectionType>()
    .Collection<MyCollectionType, MyItemType>().ItemName = "item";
```

To make the same change apply globally to all collections, you would edit the `XAutoCollections` component:

```csharp
XComponents.Component<XAutoCollections>().ItemName = "item";
```