XMachine will automatically select a constructor to use when deserializing objects from XML. Its preference is to use a public parameterless constructor.

## Constructor access

Non-public constructors are disabled by default. You can enable non-public constructors in two ways. First, if you are writing an assembly tagged with `XMachineAssemblyAttribute`, you can use the `ConstructorAccess` attribute property to set a minimum constructor access level. For example, to allow internal and protected internal constructors:

```csharp
[assembly: XMachineAssembly(ConstructorAccess = ConstructorAccess.Internal)]
```

Second, you can customize constructor access through the global `XAutoConstructors` component by setting the `AccessIncluded` property. This setting will only affect types defined in assemblies other than `mscorlib` and not tagged with `[XMachineAssembly]`.

```csharp
XComponents.Component<XAutoConstructors>().AccessIncluded = ConstructorAccess.Internal;
```

## Delegate constructors

You can manually assign a constructor method by passing a delegate to the `XConstructor` component. This method can be used to construct objects with parameterized constructors, as long as the arguments are not instance-specific.

```csharp
XDomain.Global.Reflect<MyType>().Constructor(() => new MyType("aGlobalArgument", 42));
```

## Parameterized constructors

If XMachine cannot find an accessible parameterless constructor, it will attempt to find an accessible parameterized constructor, matching the parameters of the constructor by name and type to the object's serializable properties.

For example, the following class's constructor would be automatically recognized. (Note that the matching of parameter and property names ignores case.)

```csharp
public class Account
{
    public Account(string name) => Name = name;

    public string Name { get; set; }
    public double Balance { get; set; }
}
```

You can manually instruct XMachine to use a parameterized constructor through the `ConstructWith` methods on the `XProperties<T>` component. This lets you use properties that were not automatically assigned when the type was reflected, such as fields or inaccessible properties. For example, if the `Account.Name` property were readonly, you would write:

```csharp
public class Account
{
    public Account(string name) => Name = name;

    public string Name { get; }
    public double Balance { get; set; }
}
```

```csharp
XType<Account> xType = XDomain.Global.Reflect<Account>();
xType.AddProperty(x => x.Name);
xType.ConstructWith(x => x.Name);
```

### Warning: circular references

Normally, XMachine can handle circular [references](References). An object `a` may reference `b`, and `b` may reference `a`, and both `a` and `b` can be serialized and deserialized as reference types without a problem.

However, parameterized constructors create an exception to this rule. If `a` references `b` as one of its constructor parameters, and `b` references `a` as one of its constructor parameters, neither `a` nor `b` can be constructed until the other has been constructed. In this case, a circular reference will make it impossible to deserialize `a` and `b`.

A cautious best practice is to only use constructors that take simple objects as parameters, where "simple" means an object that does not itself contain other reference-type objects.