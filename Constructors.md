By default, XMachine will use only a public parameterless constructor to instantiate objects as they are read from XML. If you are writing an assembly tagged with `XMachineAssemblyAttribute`, you can customize this restriction through a property on the attribute. For example, to allow for internal and protected internal constructors:

```csharp
[assembly: XMachineAssembly(ConstructorAccess = ConstructorAccess.Internal)]
```

For types not in `mscorlib` or in a tagged assembly, you can customize constructor access through the global `XAutoConstructors` component.

```csharp
XComponents.Component<XAutoConstructors>().AccessIncluded = ConstructorAccess.Internal;
```

## Parameterized constructors

A simple form of construction with parameters can be achieved by passing a delegate to the `XConstructor` component.

```csharp
XDomain.Global.Reflect<MyType>().Constructor(() => new MyType("anArgument", 42));
```

This allows you to construct objects with parameters as long as the values don't depend on serialized information about the object instance.

Constructors with instance-specific parameters are supported through methods on the `XProperties<T>` component. With these methods, you can direct a type to wait until some of its [properties](Properties) have been deserialized before constructing the object. The component will then pass those properties as arguments to a constructor. You can specify the constructor yourself or let XMachine find one with parameters whose types and names match those of the specified properties. The matching routine ignores case, but you have to declare properties in the same order as they appear in the constructor definition.

```csharp
public class Account
{
    public MyType(string name) => Name = name;

    public string Name { get; set; }
    public double Balance { get; set; }
}

// To use the above constructor, call:
XDomain.Global.Reflect<Account>().ConstructWith(x => x.Name, (name) => new Account(name));
// Or, because the name and order of parameters match, we can shorten this to:
XDomain.Global.Reflect<Account>().ConstructWith(x => x.Name);
```

This method lets you use any constructor as long as the parameters are identical to one of the object's serialized properties. For even more flexibility, you can combine the `ConstructWith` method above with methods that add new properties. For example, if you had the `struct` type below:

```csharp
public readonly struct Vector2F
{
    public readonly float X, Y;

    public Vector2F(float x, float y)
    {
        this.x = x;
        this.y = y;
    }
}
```

`ConstructWith` would not suffice to deserialize this object, because `x` and `y` are fields and are therefore not automatically written to XML. The solution is to add new properties representing `x` and `y`. The extension method to do this is very simple:

```csharp
XType<Vector2F> vectorType = XDomain.Global.Reflect<Vector2F>();

XProperty<Vector2F, float> 
    x = vectorType.AddProperty(v => v.X),
    y = vectorType.AddProperty(v => v.Y);

vectorType.ConstructWith(x, y);
```

### Warning: circular references

Normally, XMachine can handle circular [references](References). An object `a` may reference `b`, and `b` may reference `a`, and both `a` and `b` can be serialized and deserialized as reference types without a problem.

However, parameterized constructors create an exception to this rule. If `a` references `b` as one of its constructor parameters, and `b` references `a` as one of its constructor parameters, neither `a` nor `b` can be constructed until the other has been constructed. In this case, a circular reference will make it impossible to deserialize `a` and `b`.

A cautious best practice is to only use constructors that take simple objects as parameters, where "simple" means an object that does not itself contain other reference-type objects.