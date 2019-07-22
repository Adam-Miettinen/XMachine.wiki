XMachine uses a component-based framework on all its major classes. You can add custom components to several classes:

* The `XType<T>` class accepts `XTypeComponent<T>`,
* The `XReader` class accepts `XReaderComponent`, 
* The `XWriter` class accepts `XWriterComponent`, and
* The static `XComponents` class accepts `XMachineComponent`,

## XTypeComponent<T>

An `XTypeComponent<T>` performs special read/write tasks for objects of type `T`. This type is exact: the behaviour of `XType<BaseType>` is not automatically inherited by `XType<DerivedType>`.

```csharp
public abstract class XTypeComponent<TType> : IXComponent
{
    public bool Enabled { get; set; } = true;

    protected virtual void OnInitialized(XType<TType> xType) {}

    protected virtual bool OnRead(XType<TType> xType, IXReadOperation reader, XElement element, 
        Type expectedType, out TType result) {}

    protected virtual bool OnRead(XType<TType> xType, IXReadOperation reader, XAttribute attribute, 
        Type expectedType, out TType result) {}

    protected virtual void OnBuild(XType<TType> xType, IXReadOperation reader, XElement element, 
        ObjectBuilder<TType> objectBuilder) {}

    protected virtual bool OnWrite(XType<TType> xType, IXWriteOperation writer, TType obj, 
        XElement element) => false;

    protected virtual bool OnWrite(XType<TType> xType, IXWriteOperation writer, TType obj, 
        XAttribute attribute) => false;
}
```

## XReaderComponent

## XWriterComponent

## XMachineComponent

The `XMachineComponent` class is registered statically and affects all `XMachine` code. It is mainly useful to automatically register other components.

```csharp
public abstract class XMachineComponent : IXComponent
{
    public bool Enabled { get; set; } = true;

    protected virtual void OnInspectType(Type type) {}

    protected virtual void OnCreateDomain(XDomain domain) {}

    protected virtual void OnCreateXType<T>(XType<T> xType) {}

    protected virtual void OnCreateXTypeLate<T>(XType<T> xType) {}

    protected virtual void OnCreateReader(XReader reader) {}

    protected virtual void OnCreateWriter(XWriter writer) {}
}
```

Examples of `XMachineComponent` include `XAutoCollections` and `XAutoProperties`, which use `OnCreateXType<T>(XType<T>)` to add `XTypeComponent<T>` objects that handle reading and writing collection items and object properties.

Another example is `XIdentifiers`, which uses `OnCreateReader(XReader)` and `OnCreateWriter(XWriter)` to add `XReaderComponent` and `XWriterComponent` objects that handle the serialization of references.

The `OnInspectType` method is called early, either when the component is registered with `XComponents.Register(XMachineComponent)` or when a new assembly is loaded into the application domain. If an assembly has the `[XMachineAssembly]` attribute, XMachine scans every type in the assembly* and allows components to collect information from it.

\* Except for arrays, generic parameters, constructed generic types, COM/interop types, and types that have the `[XIgnore]` attribute.
