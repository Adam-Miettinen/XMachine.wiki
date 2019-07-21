By default, XMachine will use only a public parameterless constructor to instantiate objects read from XML. This restriction is customizable through the `XAutoConstructors` component. For example, to allow public, protected internal and internal constructors:

```csharp
XComponents.Component<XAutoConstructors>().AccessIncluded = ConstructorAccess.Internal;
```

You can also use a delegate of type `Func<T>` to construct objects of type `T`. The delegate is passed to an `XType<T>` through the `XConstructor` component.

```csharp
XDomain.Global.Reflect<MyType>().Constructor(() => new MyType("anArgument", 42));
```

## Constructors with parameters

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