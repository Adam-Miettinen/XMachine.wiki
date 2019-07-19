The `[XTypeRule]` attribute lets you mark public static methods to be called whenever `XType<T>` objects are created and where `T` satisfies certain conditions.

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
static void BookRule(XType<Book> xType)
{
    // Doesn't write LastCheckout to XML if it was more than a week ago
    TimeSpan week = TimeSpan.FromDays(7);
    xType.Property(x => x.LastCheckout).WriteIf(x => 
        x.LastCheckout > DateTime.Now.Subtract(week));
}
```

## Generic rules

Generic `XTypeRule` methods are supported, allowing you to apply the same behaviour to all types that derive from a base type. To make the above example work for all types that derive from `Book`, you would write:

```csharp
[XTypeRule]
static void DerivedBookRule<T>(XType<T> xType) where T : Book
{
    TimeSpan week = TimeSpan.FromDays(7);
    xType.Property(x => x.LastCheckout).WriteIf(x => 
        x.LastCheckout > DateTime.Now.Subtract(week));
}
```