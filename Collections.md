XMachine automatically supports serialization and deserialization for the following collection types:

* Arrays of any rank
* Implementers of `IEnumerable`, where `IEnumerator GetEnumerator()` is implemented. Including, in order of priority:
** `IDictionary<TKey, TValue>`, where `bool ContainsKey(TKey key)`, the set accessor for `TValue this[TKey key]`, and `void Add(TKey key, TValue value)` are implemented.
** `IDictionary`, where `bool Contains(object key)`, the set accessor for `object this[object key]`, and `void Add(object key, object value)` are implemented.
** `ICollection<T>`, where `void Add(T item)` is implemented.
** `IList`, where `void Add(object value)` is implemented.
* Serialization for readonly collections is a pending feature.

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

The `KeyValuePair<TKey, TValue>`

## Customizing collections

You can customize the behaviour of a collection type using the `XCollection<TCollection, TItem>` component. This is the base class for all the `XTypeComponent<T>` objects that manage collection behaviour. Retrieve the component using the extension method `XType<T>.Collection<TCollection, TItem>()`.

To change the element name of collection elements from `li` to something else:

```csharp
XDomain.Global.Reflect<MyCollectionType>()
    .Collection<MyCollectionType, MyItemType>().ItemName = "MyItemElementName";
```

This would affect only the type `MyCollectionType`. To make the same change apply globally to all collections, you would edit the same property of the `XMachineComponent` called `XAutoCollections`:

```csharp
XComponents.Component<XAutoCollections>().ItemName = "MyItemElementName";
```

### Disable collections

Like all components, you can disable or remove the `XAutoCollections` and `XCollection<TCollection, TItem>` components if you want to handle collection-like code on your own.

```csharp
XCollection<MyCollectionType, MyCollectionItem> xCollection =
    XDomain.Global.Reflect<MyCollectionType>().Collection<MyCollectionType, MyCollectionItem>();
// To disable for a type
xCollection.Disable();
// To remove for a type
XDomain.Global.Reflect<MyCollectionType>().Deregister(xCollection);


XMachineComponent xAutoCollections = XComponents.Component<XAutoCollections>();
// To disable for all future types
xAutoCollections.Disable();
// To remove for all future types
XComponents.Deregister(xAutoCollections);
```

### Dictionary entries

The types `System.Collections.Generic.KeyValuePair<TKey, TValue>` and `System.Collections.DictionaryEntry` will automatically be serialized as a pair of elements, as shown in the above example. You can customize their element names in the same way:

```csharp
XComponents.Component<XAutoCollections>().KeyName = "MyDictionaryKeyName";
XComponents.Component<XAutoCollections>().ValueName = "MyDictionaryValueName";
```