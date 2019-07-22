By default, XMachine will use only a public parameterless constructor to instantiate objects as they are read from XML. This restriction is customizable through the `XAutoConstructors` component. For example, to allow public, protected internal and internal constructors:

```csharp
XComponents.Component<XAutoConstructors>().AccessIncluded = ConstructorAccess.Internal;
```

For individual types, you can pass a custom `Func<T>` delegate as a constructor. This allows you to pass global arguments to a parametered constructor.

```csharp
XDomain.Global.Reflect<MyType>().Constructor(() => new MyType("anArgument", 42));
```

## Constructors with parameters

XMachine supports constructors with parameters through the `XProperties<T>` component. You can direct a type to wait until some of its [properties](Properties) have been deserialized before constructing, then to pass those properties as arguments to a constructor. You can specify the constructor yourself, or XMachine will find one with parameters whose types and names match those of the specified properties. The matching routine ignores case, but you have to declare properties in the same order as they appear in the constructor definition.

```csharp
public class Account
{
    public MyType(string name) => Name = name;

    public string Name { get; set; }
    public double Balance { get; set; }
}

// To use the above constructor, call:
XDomain.Global.Reflect<Account>().ConstructWith(x => x.Name);
// Or:
XDomain.Global.Reflect<Account>().ConstructWith(x => x.Name, (name) => new Account(name));
```

You can combine the `ConstructWith` extension method with methods to add new properties. The following example serializes a 2D vector type, but any immutable object is serializable by this method.

```csharp
public readonly struct Vector2F
{
    public readonly float x, y;

    public Vector2F(float x, float y)
    {
        this.x = x;
        this.y = y;
    }
}
```

```csharp
XType<Rect2F> rect = XDomain.Global.Reflect<Rect2F>();

XProperty<Rect2F, float> 
    x = rect.AddProperty("x", get: r => r.x),
    y = rect.AddProperty("y", get: r => r.y);

rect.ConstructWith(x, y);
```

The automatic recognition of constructors with parameters is a pending feature.

### Warning: circular references

Normally, XMachine can handle circular [references](References). An object `a` may reference `b`, and `b` may reference `a`, and both `a` and `b` can be serialized and deserialized as reference types.

However, constructors with parameters create an exception to this rule. If `a` references `b` as one of its constructor parameters, and `b` references `a` as one of its constructor parameters, neither `a` nor `b` can be constructed until the other has been constructed. In this case, a circular reference will make it impossible to deserialize `a` and `b`.

A cautious best practice is to only use constructors that take simple objects as parameters, objects that do not themselves contain other reference-type objects.