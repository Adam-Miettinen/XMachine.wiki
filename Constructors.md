By default, XMachine will use only a public parameterless constructor to instantiate objects read from XML. This restriction is customizable through the `XAutoConstructors` component. For example, to allow public, protected internal and internal constructors:

```csharp
XComponents.Component<XAutoConstructors>().AccessIncluded = ConstructorAccess.Internal;
```

You can also use a delegate of type `Func<T>` to construct objects of type `T`. Pass your delegate to the `XConstructor` component on an `XType<T>`.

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

### Circular references

Normally, XMachine can handle circular references. An object `a` may reference `b`, and `b` may reference `a`, and both `a` and `b` can be serialized and deserialized as reference types.

However, constructors with parameters create an exception to this rule. If `a` references `b` as one of its constructor parameters, and `b` references `a` in one of its constructor parameters, neither `a` nor `b` can be constructed until the other has been constructed. In this case, a circular reference will make it impossible to deserialize `a` and `b`.