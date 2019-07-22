The `[XTypeRule]` attribute lets you mark public static methods to be called whenever `XType<T>` objects are created.

```csharp
public class Book
{
    public string Title { get; set; }
    public string Author { get; set; }
    public DateTime LastCheckout { get; set; }
}
```

```csharp
[XTypeRule]
public static void BookRule(XType<Book> xType)
{
    // Don't write LastCheckout to XML if it was more than a year ago
    TimeSpan year = TimeSpan.FromDays(365);
    xType.Property(x => x.LastCheckout).WriteIf = x => 
        x.LastCheckout < DateTime.Now.Subtract(year));
}
```

Remember: the `[XTypeRule]` attribute will only be recognized on public static methods declared in public classes in assemblies that have the `[XMachineAssembly]` attribute. (To add the assembly attribute, just add `[assembly: XMachineAssembly]` outside a type declaration anywhere in your project, ideally in your _AssemblyInfo.cs_ file.)

## Generic rules

Generic `XTypeRule` methods are supported, allowing you to apply the same behaviour to all types that derive from a base type. To make the above example work for all types that derive from `Book`, you would write:

```csharp
[XTypeRule]
public static void DerivedBookRule<T>(XType<T> xType) where T : Book
{
    TimeSpan year = TimeSpan.FromDays(365);
    xType.Property(x => x.LastCheckout).WriteIf = x => 
        x.LastCheckout < DateTime.Now.Subtract(year));
}
```

Methods with complex generic signatures might not be recognized properly, but at least the following signatures are supported:

```csharp
[XTypeRule]
public static void Rule<T>(XType<T> xType) where T : MyClass, IMyInterface
```

```csharp
[XTypeRule]
public static void Rule<T,V>(XType<MyGenericType<T,V>> xType)
```

## Runtime rules

You can also add `XTypeRule` methods at runtime. Add these rules as early as possible, before any types have been reflect in the `XDomain`, because rules will apply only to `XType<T>` objects generated after the rule has been registered.

```csharp
XComponents.Component<XTypeRules>().AddRule(
    rule: (XType<Book> xType) => 
    {
        TimeSpan year = TimeSpan.FromDays(365);
        xType.Property(x => x.LastCheckout).WriteIf = x => 
            x.LastCheckout < DateTime.Now.Subtract(year));
    },
    inherit: true);
```