XMachine uses a component-based framework on all its major classes. You can add custom components to several classes:

* The `XType<T>` class accepts `XTypeComponent<T>`,
* The `XReader` class accepts `XReaderComponent`, 
* The `XWriter` class accepts `XWriterComponent`, and
* The static `XComponents` class accepts `XMachineComponent`,

## XTypeComponent<T>

An `XTypeComponent<T>` performs special read/write tasks for objects of type `T`. This type is exact: the behaviour of `XType<BaseType>` is not automatically inherited by `XType<DerivedType>`.

```csharp
public abstract class XTypeComponent<T> : IXComponent
{
    protected virtual void OnInitialized(XType<T> xType) {}

    protected virtual bool OnRead(XType<T> xType, IXReadOperation reader, 
        XElement element, Type expectedType, out T result) {}

    protected virtual bool OnRead(XType<T> xType, IXReadOperation reader, 
        XAttribute attribute, Type expectedType, out T result) {}

    protected virtual void OnBuild(XType<T> xType, IXReadOperation reader, 
        XElement element, ObjectBuilder<T> objectBuilder) {}

    protected virtual bool OnWrite(XType<T> xType, IXWriteOperation writer, 
        T obj, XElement element) => false;

    protected virtual bool OnWrite(XType<T> xType, IXWriteOperation writer, 
        T obj, XAttribute attribute) => false;
}
```

The `OnRead` methods are called early in a read operation. These methods are used by `XTexter<T>` (see [Custom Serialization](Custom-Serialization)) to read the object directly from string data. If `OnRead` returns true, the `out` parameter is taken as the deserialized result and no further processing on that XML is performed.

The `OnBuild` method is called after `OnRead` and includes an additional argument: an instance of `ObjectBuilder<T>`. This object wraps the deserialized object in its `Object` property, and allows components to add tasks through `AddTask(Func<bool>)` that must be finished before the object is considered finished. A task (which is a delegate of type `Func<bool>` is finished when it returns true.

The `OnWrite` methods are straightforward: they are called when the user or another component has asked that an object be written to an element or attribute.

## XReaderComponent

The `XReaderComponent` class plugs into an instance of `XReader` to extend its functionality. The only example of this kind of component in vanilla XMachine is `XIdentifierReader`, a class that handles [reading with references](References).

```csharp
public abstract class XReaderComponent : IXComponent
{
    protected virtual bool OnRead(IXReadOperation reader, XElement element, 
        Type expectedType, Func<object, bool> assign, out Func<bool> task) {}

    protected virtual bool OnRead(IXReadOperation reader, XAttribute attribute, 
        Type expectedType, Func<object, bool> assign, out Func<bool> task)
    {
        task = null;
        return false;
    }

    protected virtual void OnSubmit(IXReadOperation reader, object obj, 
        out Func<bool> task) => task = null;
}
```

The `OnRead` methods are called early in the process of reading from an `XElement` or `XAttribute`, before any `XTypeComponent<T>` methods are called. If an `OnRead` method returns true, the out parameter is added to the `XReader`'s queue of tasks and all further processing of the current XML object stops.

The `OnSubmit` method is called whenever an object is submitted to the `XReader`. This happens when you submit contextual objects and when objects read from XML are constructed.

## XWriterComponent

The `XWriterComponent` is very similar to `XReaderComponent`. Its `OnWrite` methods will be called early on in the writing process, and its `OnSubmit` method will be called when a contextual object is submitted or after an object has been written to XML. 

```csharp
public abstract class XWriterComponent : IXComponent
{
    protected virtual bool OnWrite(IXWriteOperation writer, object obj, 
        XElement element) => false;

    protected virtual bool OnWrite(IXWriteOperation writer, object obj, 
        XAttribute attribute) => false;

    protected virtual void OnSubmit(IXWriteOperation writer, object obj) { }
}
```

## XMachineComponent

The `XMachineComponent` class is registered statically and affects all `XMachine` code. It is mainly useful to automatically register other components.

```csharp
public abstract class XMachineComponent : IXComponent
{
    protected virtual void OnInspectType(Type type) {}

    protected virtual void OnCreateDomain(XDomain domain) {}

    protected virtual void OnCreateXType<T>(XType<T> xType) {}

    protected virtual void OnCreateXTypeLate<T>(XType<T> xType) {}

    protected virtual void OnCreateReader(XReader reader) {}

    protected virtual void OnCreateWriter(XWriter writer) {}
}
```

Examples of `XMachineComponent` include `XAutoCollections` and `XAutoProperties`, which use `OnCreateXType<T>(XType<T>)` to add `XTypeComponent<T>` objects that handle reading and writing [collection items](Collections) and [object properties](Properties).

Another example is `XIdentifiers`, which uses `OnCreateReader(XReader)` and `OnCreateWriter(XWriter)` to add `XReaderComponent` and `XWriterComponent` objects that handle the serialization of references.

The `OnInspectType` method is called early, either when the component is registered with `XComponents.Register(XMachineComponent)` or when a new assembly is loaded into the application domain. If an assembly has the `[XMachineAssembly]` attribute, XMachine scans the public types defined in the assembly* and allows components to process them.

\* Except for arrays, generic parameters, constructed generic types, COM/interop types, and types that have the `[XIgnore]` attribute.
