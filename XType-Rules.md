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

The generic method will be recognized and applied as long as the method's generic type parameters are recoverable from the method arguments alone. For example, the following signature would work, because both `TKey` and `TValue` can be determined from the `xType` argument.

```csharp
[XTypeRule]
public static void MyDictionaryRule<TKey,TValue>(XType<Dictionary<TKey,TValue>> xType) 
    where TKey : IMyInterface
```

But the signature below would not work, because `V` cannot be determined from `xType`:

```csharp
[XTypeRule]
public static void Rule<T,V>(XType<T> xType) where T : V
```

## Runtime rules

You can also add and remove rules at runtime using the `XTypeRules` component. Methods passed at runtime don't have to be static, letting you do something like this:

```csharp
public class MyType
{
    public void InstanceXRule(XType<MyType> xType)
    {
        // ...
    }
}
```
```csharp
MyType obj = new MyType();
XComponents.Component<XTypeRules>().Add(x => obj.InstanceXRule(x));
```