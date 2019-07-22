For `XMachine` users with questions about performance, I have the following recommendations:

## XDomain

The biggest source of overhead in XMachine is the `XDomain` object, which stores (via `XNamer`) a mapping between `XName` objects and `Type` objects, plus a mapping between `Type` objects and `XType<T>` objects, the latter of which may contain several components each.

I recommend using only a single instance of `XDomain`. The `XDomain.Global` property exists for this purpose; an instance will be initialized the first time you or an extension method access it. The methods in `XDomain` are thread-safe, so you can share your single instance of `XDomain` across multiple threads.

If you have finished all XML operations, or don't expect to use `XMachine` for a significant amount of time and want to free up a bit of memory, you can make the global instance eligible for garbage collection with:

```csharp
XDomain.Global = null;
```

## XReader and XWriter

`XReader` and `XWriter` are meant to represent a single read or write operation that will be reversed with a single read or write operation. Though it is possible to reuse `XReader` and `XWriter` across multiple operations, I advise against it.

The main performance concern is that, if you have identified any types to be serialized by reference, then `XReader` and `XWriter` will maintain references to all objects (and their assigned IDs) that have been read or written so far. These references will prevent garbage collection. This might be desirable in specific use cases, but not in the usual case. Both `XReader` and `XWriter` can be instantiated and disposed of very quickly, so it is best to create them as needed.

Though acquiring one of these objects from an `XDomain` or an extension method is a thread-safe operation, the methods of `XReader` and `XWriter` are not thread-safe. Each individual read or write operation should be conducted on a single thread.