To write an object of type `MyType` to `MyFile.xml`.

`XDomain.Global.WriteTo(new MyType(), "MyFile.xml");`

To read that object back into memory:

`MyType obj = XDomain.Global.ReadFrom<MyType>("MyFile.xml");`

## IXReader and IXWriter

## File I/O

XCollator