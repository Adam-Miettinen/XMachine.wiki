XMachine automatically supports serialization and deserialization for the following collection types:

* Arrays of any rank
* Implementers of `IEnumerable`, where `IEnumerator GetEnumerator()` is implemented, including:
** `ICollection<T>`, where `void Add(T obj)` is implemented.
** `IList`, where `void Add(object obj)` is implemented.
** `IDictionary<TKey, TValue>`, where `bool ContainsKey(TKey key)`, the set accessor for `TValue this[TKey key]`, and `void Add(TKey key, TValue value)` are implemented.
** `IDictionary`, as above.

By default, collection items are read and written as nested sub-elements, e.g. `<li>CollectionItem</li>`. For example, the following code:

```csharp
XmlTools.WriteToElements(new object[] 
{
    new List<string>() { "One", "Two" }),
    new int[] { 1, 2 }),
    new Dictionary<string, int>() { { "One", 1 }, { "Two", 2 } }
},
"MyFile.xml");
```

Produces an XML file of:

```xml
<xml>
    <List.-String->
        <li>One</li>
        <li>Two</li>
    </List.-String->

    <Array1.-Int32->
        <li>1</li>
        <li>2</li>
    </Array1.-Int32->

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

You can customize the behaviour of a collection type using the `XCollection<TCollection, TItem>` component. This component is accessed via `XType<T>.Collection<TCollection, TItem>()`. For example, to change the element name of collection elements from `li` to `item`:

```csharp
XDomain.Global.Reflect<MyCollectionType>()
    .Collection<MyCollectionType, MyItemType>().ItemName = "item";
```

To make the same change apply globally to all collections, you would edit the `XAutoCollections` component:

```csharp
XComponents.Component<XAutoCollections>().ItemName = "item";
```