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
XDomain.Global.Reflect<MyType>().Texter(
    reader: text => 
        {
            string[] xy = text.Split(",");
            return new Point(float.Parse(xy[0]), float.Parse(xy[1]));
        },
    writer: point => string.Concat(point.X, ",", point.Y));
```