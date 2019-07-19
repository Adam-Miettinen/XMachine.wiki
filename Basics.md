Most of the features of XMachine can be accessed through the static methods available in `XmlTools`.

To write an object of type `MyType` to `MyFile.xml`.

`XmlTools.WriteTo(new MyType(), "MyFile.xml");`

And to read that object back into memory:

`MyType obj = XmlTools.ReadFrom<MyType>("MyFile.xml");`

You don't need to provide the generic argument; it just performs the cast for you. This also works:

`MyType obj = (MyType)XmlTools.ReadFrom("MyFile.xml");`

## IXReader and IXWriter

## File I/O

XCollator