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

rect.ConstructWith(x, y, w, h);
```