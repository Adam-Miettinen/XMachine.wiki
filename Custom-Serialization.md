## XTexter

```csharp
public readonly struct Point
{
    public readonly float X, Y;

    public Point(float x, float y)
    {
        X = x;
        Y = y;
    }
}
```

```csharp
XDomain.Global.Reflect<Point>().Texter(
    reader: text => 
        {
            string[] xy = text.Split(",");
            return new Point(XmlTools.ReadFloat(xy[0]), XmlTools.ReadFloat(xy[1]));
        },
    writer: point => string.Concat(point.X, ",", point.Y));
```

## XBuilder