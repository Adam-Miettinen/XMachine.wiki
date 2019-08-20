Most of the features of XMachine can be accessed through the static methods available in `XmlTools`. For example, to write an object of type `MyType` to `MyFile.xml`.

```csharp
XmlTools.WriteTo(new MyType(), "MyFile.xml");
```

And to read that object back into memory:

```csharp
MyType obj = XmlTools.ReadFrom<MyType>("MyFile.xml");
// Or:
MyType obj = XmlTools.ReadFrom("MyFile.xml") as MyType;
```

A simple program that used XMachine to store a configuration file might look like:

```csharp
using XMachine;

[assembly: XMachineAssembly]

public class Program
{
    public static IDictionary<string, string> Settings { get; private set; }

    [STAThread]
    private static void Main(string[] args)
    {
        Settings = XmlTools.ReadFrom<IDictionary<string, string>>("Settings.xml");
        new Program().Run();
    }

    protected void OnProgramClosing(EventArgs args) =>
         XmlTools.WriteTo(Settings, "Settings.xml");
}
```