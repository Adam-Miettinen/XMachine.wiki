XMachine provides two abstract options for custom serialization in addition to extending the functionality of the library through [components](Components). `XTexter<T>` is the simpler option, while `XBuilder<T>` is more elaborate and flexible. The `XmlTools` class also contains various useful methods for reading and writing primitive objects.

## XTexter

For simple types, you can use an `XTexter` object to tell XMachine how to read and write them as strings. For example, take a simple 2D vector struct:

```csharp
public readonly struct Vector2F
{
    public readonly float X, Y;

    public Point(float x, float y)
    {
        X = x;
        Y = y;
    }
}
```

To enable serialization for this struct:

```csharp
XDomain.Global.Reflect<Vector2F>().Texter(
    reader: text => 
        {
            string[] xy = text.Split(",");
            return new Vector2F(XmlTools.ReadFloat(xy[0]), XmlTools.ReadFloat(xy[1]));
        },
    writer: obj => string.Concat(obj.X, ",", obj.Y));
```

The `writer` delegate is optional: if omitted, the type's `ToString()` method will be used.

## XBuilder

`XBuilder<T>` gives you full control over reading and writing objects. It uses a pair of methods, `OnBuild` for reading and `OnWrite` for writing.

```csharp
public abstract class XBuilder<T>
{
    protected abstract void OnBuild(XType<T> xType, IXReadOperation reader, 
        XElement element, ObjectBuilder<T> objectBuilder);

    protected abstract bool OnWrite(XType<T> xType, IXWriteOperation writer, 
        T obj, XElement element);
}
```

**Writing with XBuilder** is straightforward: the `XElement` argument is the XML element to which your object should be written, and the `IXWriteOperation` object gives you access to methods to create elements and attributes. Any XML you create with these methods will properly take into account [references](References), [properties](Properties), [collections](Collections), etc. It will look just like the XML that XMachine automatically creates.

**Reading with XBuilder** is more complex because of the possibility of backward and circular references. Objects you request that `IXReadOperation` deserialize might not be available right away: their construction might be delayed as they wait for the object to which they refer to be read from later in the XML document.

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