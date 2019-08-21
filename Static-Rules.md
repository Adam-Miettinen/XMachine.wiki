XMachine offers three custom attributes that let you run execute code when certain serialization events occur: `[XMachineRule]`, `[XDomainRule]` and `[XTypeRule]`. These attributes can be applied to public static methods declared in a public class defined in an assembly that has the `[XMachineAssembly]` attribute.

## XMachineRule

A method with a `void` return type and no parameters can have the `[XMachineRule]` attribute. These methods will be invoked by XMachine as soon as the assemblies containing them are scanned, so it is guaranteed to happen before any of the types in that assembly have been reflected by an `XDomain` or involved in a serialization operation.

For example, you might use this attribute to register an `XIdentifier` on a type that is to be [serialized by reference](References).

```csharp
[assembly: XMachineAssembly]

public class Program
{
    [XMachineRule]
    public static void GlobalXmlRule() => 
        XmlTools.Identify((MyReferenceType x) => x.ToString())
}
```

## XDomainRule

Methods with a signature of `public static void DomainRule(XDomain domain)` can be tagged with the `[XDomainRule]` attribute. They will be invoked any time an `XDomain` instance is created. The `XDomain` object gives you access to an `XNamer` (see [Names](Names)) and to `XType<T>`s.

```csharp
[XDomainRule]
public static void GlobalDomainRule(XDomain domain)
{
    domain.Namer[typeof(MyType)] = "SpecialNameForMyType";

    XType<MyType> myType = domain.Reflect<MyType>();
    XProperty<MyType, string> ppty = 
        myType.AddProperty(x => x.ReadOnlyStringProperty);
    ppty.WriteAsAttribute();
    myType.ConstructWith(ppty);
}
```

## XTypeRule

A method with the signature of `public static void MyTypeRule(XType<MyType> xType)` can be tagged with the `[XTypeRule]` attribute. The method will then be invoked whenever a matching `XType<T>` object is created.

The `[XTypeRule]` attribute supports methods with generic signatures, which makes it quite powerful. By specifying a generic method, you can apply the same customizations to both a type and all of its subtypes. For example, if you had a class `Book` for which several subclasses existed, you could write:

```csharp
public class Book
{
    public string Title { get; set; }
    public string Author { get; set; }
    public DateTime LastCheckout { get; set; }
}

public sealed class PictureBook : Book
{
    public Bitmap Picture { get; set; }
}
```

```csharp
[XTypeRule]
public static void BookRule<T>(XType<T> xType) where T : Book
{
    // Don't write LastCheckout to XML if it was more than a year ago
    TimeSpan year = TimeSpan.FromDays(365);
    xType.Property(x => x.LastCheckout).WriteIf = x => 
        x.LastCheckout < DateTime.Now.Subtract(year));
}
```