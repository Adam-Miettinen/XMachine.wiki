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
            return new Point(XmlTools.ReadFloat(xy[0]), XmlTools.ReadFloat(xy[1]));
        },
    writer: point => string.Concat(point.X, ",", point.Y));
```

The `writer` delegate is optional: if you pass nothing, the type's `ToString()` method will be used.

## XBuilder