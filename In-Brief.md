Most of the features of XMachine can be accessed through the static methods available in `XmlTools`.

To write an object of type `MyType` to `MyFile.xml`.

`XmlTools.WriteTo(new MyType(), "MyFile.xml");`

And to read that object back into memory:

`MyType obj = XmlTools.ReadFrom<MyType>("MyFile.xml");`

You don't need to provide the generic argument; doing so just performs a cast. This also works:

`MyType obj = (MyType)XmlTools.ReadFrom("MyFile.xml");`

## XDomain

Behind the scenes, all of these static methods are making calls to an instance of `XDomain`. An `XDomain` is an object that maintains a mapping between XML element names, object types, and `XType`s.

## XTypes

## IXWriter and IXReader