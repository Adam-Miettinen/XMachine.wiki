## Best practice

Here are some best practices regarding performance.

### Use a single XDomain

The biggest source of overhead in XMachine is the `XDomain` object, which stores (via `XNamer`) [a mapping](Names) between `XName` objects and `Type` objects, plus a mapping between `Type` objects and `XType<T>` objects, the latter of which may contain several [components](Components) each.

I recommend using only a single instance of `XDomain`. The `XDomain.Global` property exists for this purpose; an instance will be initialized the first time you try to serialize anything. The methods in `XDomain` are thread-safe, so you can share your single instance of `XDomain` across multiple threads.

If you have finished all XML operations, or don't expect to use `XMachine` for a significant amount of time and want to free up a bit of memory, you can make the global instance eligible for garbage collection by calling:

```csharp
XDomain.Global = null;
```

### Discard XReader and XWriter

`XReader` and `XWriter` are meant to represent a single read or write operation. Both `XReader` and `XWriter` can be instantiated and disposed of very quickly, so it is best to create them whenever needed and not persist them outside a short-lived local scope. Though it is possible to reuse `XReader` and `XWriter` across multiple operations, I advise against it.

The main performance concern here is that, if you have identified any types to be [serialized by reference](References), then `XReader` and `XWriter` will maintain pointers to all the reference-type objects (and their assigned IDs) that they have encountered so far. This will prevent garbage collection of those objects. This might be desirable in specific use cases, but not in the usual case.

Acquiring an `XReader` or `Writer` from an `XDomain` or an extension method is a thread-safe operation, but beware that the methods of `XReader` and `XWriter` themselves are not thread-safe. Each read or write operation should be conducted on a single thread.

### Ignore unused assemblies

The `XmlTools.Ignore(Assembly)` method can be used to prevent XMachine from scanning types in the given assembly. Call this method early, before you acccess any instance of `XDomain`, read or write anything, or perform any other customizations.

You can also set `XmlTools.IgnoreAll = true`, then selectively unignore assemblies you want to serialize types from with `XmlTools.UnIgnore(MyAssembly)`.