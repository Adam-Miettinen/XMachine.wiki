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
        XElement element, ObjectBuilder<T> objectBuilder);

    protected abstract bool OnWrite(XType<T> xType, IXWriteOperation writer, 
        T obj, XElement element);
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
        XElement element, ObjectBuilder<Shelf> objectBuilder)
    {
        // (Read a Shelf from XML)
    }

    protected override bool OnWrite(XType<Shelf> xType, IXWriteOperation writer, 
        Shelf obj, XElement element)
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

To help you program around that, both `IXReadOperation` and `ObjectBuilder<T>` let you schedule tasks for later completion. The following example illustrates this pattern.

Suppose we have a `Tuple<T1>` singleton type with a single readonly property, `Item1`. Tuple serialization is automatically supported by XMachine, but if we want to build our own method using `XBuilder<T>`, it might look like this:

```csharp
protected override void OnBuild(XType<Tuple<T1>> xType, IXReadOperation reader, 
    XElement element, ObjectBuilder<Tuple<T1>> objectBuilder)
{
    // Ask that the sub-element Item1 be read as an object of type T1
    reader.Read<T1>(element.Element("Item1"), value =>
    {
        // This task is run once the read operation completes
        objectBuilder.Object = new Tuple(value);

        // Return true to mark this task as complete
        return true;
    });
}
```

And for a more complicated example, consider `Tuple<T1,T2>`.

```csharp
protected override void OnBuild(XType<Tuple<T1,T2>> xType, IXReadOperation reader, 
    XElement element, ObjectBuilder<Tuple<T1,T2>> objectBuilder)
{
    // Create variables for capture that store whether the read operations have finished
    bool read1 = false, read2 = false;
    T1 item1 = default;
    T2 item2 = default;

    // Ask the reader to read Item1 and Item2 from sub-elements
    reader.Read<T1>(element.Element("Item1"), value =>
    {
        item1 = value;
        return found1 = true;
    });

    reader.Read<T2>(element.Element("Item2"), value =>
    {
        item2 = value;
        return found2 = true;
    });

    // Schedule the object builder to construct the Tuple once both values are read
    objectBuilder.AddTask(() =>
    {
        if (found1 && found2)
        {
            objectBuilder.Object = new Tuple<T1, T2>(item1, item2);
            return true;
        }
        return false;
    });
}
```

## Other components

An `XTexter<T>` or `XBuilder<T>` is expected to perform the full task of serialization for an object of type `T`. When you register an `XTexter<T>` or `XBuilder<T>` through one of the provided extension methods, all other `XTypeComponent<T>` objects on that `XType<T>` will be disabled. If you don't want this, set the `leaveCompsEnabled` optional parameter to true.

```csharp
XDomain.Global.Reflect<MyType>().Register(new XTexter<MyType>(
    reader: // reader delegate goes here,
    writer: // writer delegate goes here,
    leaveCompsEnabled: true
));
```