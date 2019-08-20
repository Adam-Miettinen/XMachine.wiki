XMachine provides two abstract options for custom serialization. `XTexter<T>` is the simpler option, while `XBuilder<T>` is more elaborate and flexible. The `XmlTools` class contains various useful methods for reading and writing primitive objects.

If these options are insufficient, you can customize XMachine even further using [components](Components).

## XTexter

For simple types, you can use an `XTexter` to read and write them as strings. Types that use `XTexter` can be written to attributes, which helps to reduce XML file size. For example, take the following `struct` that wraps a `double` object and might provide some utility methods.

```csharp
public readonly struct Money
{
    public readonly double Amount;
    public Money(double amount) => Amount = amount;
}
```

To serialize this object as plain text:

```csharp
XDomain.Global.Reflect<Money>().Texter(
    reader: text => new Money(XmlTools.ReadDouble(text)),
    writer: obj => XmlTools.Write(obj.Amount));
```

The `XmlTools` methods ensure that the objects you write will be culture/style invariant. The `writer` delegate on the `Texter` extension method is optional: if omitted, the type's `ToString()` method will be used.

## XBuilder

`XBuilder<T>` gives you full control over reading and writing objects. It uses two methods: `OnBuild` for reading and `OnWrite` for writing.

```csharp
public abstract class XBuilder<T>
{
    protected abstract void OnBuild(XType<T> xType, IXReadOperation reader, 
        XElement element, ObjectBuilder<T> objectBuilder, XObjectArgs args);

    protected abstract bool OnWrite(XType<T> xType, IXWriteOperation writer, 
        T obj, XElement element, XObjectArgs args);
}
```

### Writing with XBuilder

Writing is straightforward: the `XElement` argument is the XML element to which your object should be written, and the `IXWriteOperation` object gives you access to methods to create elements and attributes. Any XML you create with these methods will properly take into account [references](References), [properties](Properties), [collections](Collections), etc. It will look just like the XML that XMachine automatically creates.

```csharp
public class Shelf : IEnumerable<Book>
{
    private readonly Book[] books;

    public Shelf(params Book[] books) =>
        Array.Copy(books, this.books = new Book[books.Length], books.Length);

    public IEnumerator<Book> GetEnumerator() => books.GetEnumerator();
}
```

```csharp
public class ShelfBuilder : XBuilder<Shelf>
{
    protected override void OnBuild(XType<Shelf> xType, IXReadOperation reader, 
        XElement element, ObjectBuilder<Shelf> objectBuilder, XObjectArgs args)
    {
        // (Read a Shelf from XML)
    }

    protected override bool OnWrite(XType<Shelf> xType, IXWriteOperation writer, 
        Shelf obj, XElement element, XObjectArgs args)
    {
        foreach (Book book in obj)
        {
            element.Add(writer.WriteElement(book));
        }
    }
}
```

```csharp
XDomain.Global.Reflect<Shelf>().Builder(new ShelfBuilder());
```

### Reading with XBuilder

Reading is more complex because of the possibility of backward and circular references. Objects you request that `IXReadOperation` deserialize might not be available right away: their construction might be delayed as they wait for the object to which they refer to be read from later in the XML document.

To help you program around that, `IXReadOperation` lets you schedule tasks for later completion. The following example illustrates this pattern.

In the above example of `Shelf`, `Book` might be a reference type, meaning that a call to `IXReadOperation.Read` might not complete until the definition of the `Book` object is found later in the document. The suggested way to deserialize a `Shelf` is as follows:

```csharp
protected override void OnBuild(XType<Shelf> xType, IXReadOperation reader, 
    XElement element, ObjectBuilder<Shelf> objectBuilder, XObjectArgs args)
{
    // Set up to read books
    IEnumerable<XElement> bookElements = element.Elements();
    Book[] books = new Book[bookElements.Count()];

    // Ask the reader to start reading
    int i = 0;
    foreach (XElement el in bookElements)
    {
        int idx = i++;
        reader.Read<Book>(el, book =>
        {
            books[idx] = book;
            return true;
        });
    }

    // Schedule the reader to construct the Shelf once all the 
    // books have been read
    reader.AddTask(this, () =>
    {
        if (!books.Contains(null))
        {
            objectBuilder.Object = new Shelf(books);
            return true;
        }
        return false;
    });
}
```

## Other components

An `XTexter<T>` or `XBuilder<T>` is expected to perform the full task of serialization for an object of type `T`. When you register an `XTexter<T>` or `XBuilder<T>` through one of the provided extension methods, all other `XTypeComponent<T>` objects on that `XType<T>` will be disabled. If you want to prevent this, set the `leaveCompsEnabled` optional parameter to true.

```csharp
XDomain.Global.Reflect<MyType>().Register(new XTexter<MyType>(
    reader: // reader delegate goes here,
    writer: // writer delegate goes here,
    leaveCompsEnabled: true
));
```