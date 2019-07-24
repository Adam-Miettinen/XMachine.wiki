XMachine and its components support custom exception handling. Rather than throwing every exception, which aborts methods up the stack until it is caught, you can choose to specify an exception handler (an `Action<Exception>`).

To print exceptions to the console:

```csharp
XDomain.Global.ExceptionHandler = (e) => Console.WriteLine(e.ToString());
```

Most components in XMachine have an `ExceptionHandler` property, but you only need to set it for your `XDomain` and for the global `XComponents` class. Other objects will inherit theirs from one of these two sources.