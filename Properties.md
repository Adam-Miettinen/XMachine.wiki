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
<?xml version="1.0" encoding="utf-8"?>
<MyType>
    <Name>MyName</Name>
    <Age>13.5</Age>
    <Description>
        <string>MyName is 13.5</string>
    </Description>
</MyType>
```

By default, only properties with public get and set methods are recognized by XMachine, but you can modify this behaviour by adding the `XMachineAssemblyAttribute` to your assembly. For example, if you want to design the types in your assembly around the assumption that properties with protected internal or protected set accessors will be serialized, you can write:

```csharp
[assembly: XMachineAssembly(PropertyAccess = PropertyAccess.ProtectedSet)]
```

For types that are not in `mscorlib` or in an assembly tagged with `XMachineAssemblyAttribute`, you can change the permitted access levels through the global `XAutoProperties` component.

```csharp
XComponents.Component<XAutoProperties>().PropertiesIncluded = 
    PropertyAccess.ProtectedSet;
```

## Adding Properties

New properties can be added to an `XType<T>` by providing a name, get accessor and set accessor. For example, to record `MyType.Age` in months as well as years:

```csharp
XDomain.Global.Reflect<MyType>().AddProperty(
    name: "AgeMonths", 
    get: x => x.Age * 12, 
    set: (x, val) => x.Age = val / 12);
```

The new `XProperty` doesn't have be a property in the C# sense; you can create an `XProperty` that represents a field, a transformation of a property or field, or any other data you want to persist. To add an `XProperty` that represents an actual field or property, you can abbreviate the code to:

```csharp
XDomain.Global.Reflect<MyType>().AddProperty(x => x.MyFieldOrProperty);
```

## Customizing Properties

You can get, add and remove properties through the `XProperties<T>` [component](Components) on `XType<T>`, accessible via the `XType<T>.Properties()` extension method. For example, to hide the property `MyType.Age` from the serializer, call:

```csharp
XDomain.Global.Reflect<MyType>().Properties().Remove(x => x.Age);
```

Each property is represented by an `XProperty<T, TProperty>` object that can be accessed via `XType<T>.Property(Expression<Func<T, TProperty>>)`. This object can be customized.

### WriteIf

To censor the `MyType.Name` property when `MyType.Age < 18`, you can use the `XProperty<T, TProperty>.WriteIf` property, which accepts a `Predicate<T>`.

```csharp
XDomain.Global.Reflect<MyType>().Property(x => x.Name)
    .WriteIf = (x) => x.Age >= 18;
```

### WriteAs

The `XProperty<T, TProperty>.WriteAs` property lets you change whether properties are written as elements, attributes, or inner element text. (By default, all properties are written as elements.)

```csharp
XDomain.Global.Reflect<MyType>().Property(x => x.Name).WriteAs = 
    PropertyWriteMode.Attribute;
// Or:
XDomain.Global.Reflect<MyType>().Property(x => x.Name).WriteAsAttribute();
```

XMachine will automatically adjust the `WriteAs` property if it encounters the `[XmlAttribute]` or `[XmlText]` attributes.

### WithArgs

The `XProperty<T, TProperty>.WithArgs` property passes custom arguments whenever the property is being read or written. One useful application of `WithArgs` is to specify that the property will be constructed by its owner. Instead of trying to construct the object, XMachine will retrieve it from the object that contains it.

```csharp
public class MyType
{
    public MyType() => ConstructedProperty = new Collection<string>();

    public Collection<string> ConstructedProperty { get; }
}
```

```csharp
XDomain.Global.Reflect<MyType>()
    .AddProperty(x => x.ConstructedProperty)
    .WithArgs = new XObjectArgs(ObjectHints.ConstructedByOwner);
```