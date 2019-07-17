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
    xType.Property(x => x.LastCheckout).WriteIf(x => 
        x.LastCheckout > DateTime.Now.Subtract(TimeSpan.FromDays(7)));
}
```

```csharp
[XTypeRule]
static void DerivedBookRule<T>(XType<T> xType) where T : Book
{
    xType.Property(x => x.LastCheckout).WriteIf(x => 
        x.LastCheckout > DateTime.Now.Subtract(TimeSpan.FromDays(7)));
}
```