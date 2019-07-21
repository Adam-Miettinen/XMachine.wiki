## Properties



## Collections

The contents of any array, `ICollection<T>` (including dictionaries), or `IList` will be automatically serialized and deserialized. By default, collection items are written as nested sub-elements, e.g. `<li>CollectionItem</li>`.

As an example, let's write three collection types:

```csharp
XmlTools.WriteToElements(new object[] 
{
    new List<string>() { "One", "Two" }),
    new int[] { 1, 2 }),
    new Dictionary<string, int>() { { "One", 1 }, { "Two", 2 } }
},
"MyFile.xml");
```

This operation would produce an XML file:

```xml
<xml>
    <List.-String->
        <li>One</li>
        <li>Two</li>
    </List.-String->

    <Array1.Int32>
        <li>1</li>
        <li>2</li>
    </Array1.Int32>

    <Dictionary.-String_Int32->
        <li>
            <Key>One</Key>
            <Value>1</Key>
        </li>
        <li>
            <Key>Two</Key>
            <Value>2</Key>
        </li>
    </Dictionary.-String_Int32->
</xml>
```

You can customize the behaviour of a collection type using the `XCollection<,>` component. This component is accessed via `XType<T>.Collection<T, TItem>()`. For example, to change the `XName` of collection elements from `li` to `item`:

```csharp
XDomain.Global.Reflect<MyCollectionType>()
    .Collection<MyCollectionType, MyItemType>().ItemName = "item";
```

To make the same change apply globally to all collections, you would edit the `XAutoCollections` component:

```csharp
XComponents.Component<XAutoCollections>().ItemName = "item";
```