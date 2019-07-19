## XConstructor

XMachine supports deserialization with non-public constructors and constructors with parameters.

```csharp
public readonly struct Rect2F
{
    public readonly float x, y, w, h;

    public Rect2F(float x, float y, float w, float h)
    {
        this.x = x;
        this.y = y;
        this.w = w;
        this.h = h;
    }
}
```

```csharp
XType<Rect2F> rect = XDomain.Global.Reflect<Rect2F>();

XProperty<Rect2F, float> 
    x = rect.AddProperty("x", get: r => r.x),
    y = rect.AddProperty("y", get: r => r.y),
    w = rect.AddProperty("w", get: r => r.w),
    h = rect.AddProperty("h", get: r => r.h);

rect.Properties().ConstructWith(x, y, w, h);
```

## XTexter

For simple types, you can use an `XTexter` object to tell XMachine how to read and write them as strings. For example, suppose you have a simple 2D vector type:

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
XDomain.Global.Reflect<Point>().Texter(
    reader: text => 
        {
            string[] xy = text.Split(",");
            return new Vector2F(XmlTools.ReadFloat(xy[0]), XmlTools.ReadFloat(xy[1]));
        },
    writer: point => string.Concat(point.X, ",", point.Y));
```

The `writer` delegate is optional: if you pass nothing, the type's `ToString()` method will be used.

## XBuilder

`XBuilder<T>` gives you full control over reading and writing objects with a pair of methods, `OnBuild` for reading and `OnWrite` for writing.

```csharp
public abstract class XBuilder<T>
{
    protected abstract void OnBuild(XType<T> xType, IXReadOperation reader, 
        XElement element, ObjectBuilder<T> objectBuilder);

    protected abstract bool OnWrite(XType<T> xType, IXWriteOperation writer, 
        T obj, XElement element);
}
```

**Writing with XBuilder** is straightforward: the `XElement` argument is the XML element to which your object should be written, and the `IXWriteOperation` object gives you access to methods to create elements and attributes. Any XML you create with these methods will properly take into account references, properties, collections, etc. and will look just like the XML that is XMachine automatically creates.

**Reading with XBuilder** is more complex because of the possibility of backward and circular references. These mean that objects you request that `IXReadOperation` deserialize might not be available right away.

To help you program around that, both `IXReadOperation` and `ObjectBuilder<T>` let you schedule tasks for later completion. The following example illustrates this pattern. Suppose we have a simple `Tuple<T1>` singleton type with a single readonly property, `Item1`. An `XBuilder<Tuple<T1>>` might look like:

```csharp
protected override void OnBuild(XType<Tuple<T1>> xType, IXReadOperation reader, 
    XElement element, ObjectBuilder<Tuple<T1>> objectBuilder)
{
    // Ask that the sub-element Item1 be read as an object of type T1
    reader.Read<T1>(element.Element("Item1"), value =>
    {
        // This task is run once the read operation completes
        objectBuilder.Object = new Tuple(value);

        // Return true if this task should be marked as complete, and false otherwise
        return true;
    });
}
```

And for a more complicated example, consider `Tuple<T1,T2>`.

```csharp
protected override void OnBuild(XType<Tuple<T1,T2>> xType, IXReadOperation reader, 
    XElement element, ObjectBuilder<Tuple<T1,T2>> objectBuilder)
{
    bool read1 = false, read2 = false;
    T1 item1 = default;
    T2 item2 = default;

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