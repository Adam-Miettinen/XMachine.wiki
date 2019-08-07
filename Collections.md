XMachine automatically supports serialization and deserialization for a variety of types that implement `IEnumerable`. The supported collection types are:

* Arrays of any rank, including jagged arrays and arrays with non-zero lower bounds.
* Implementations of `IDictionary<TKey, TValue>` with WAI `ContainsKey`, `Add` and `this[TKey key]` set accessor.
* Implementations of `IDictionary` with WAI `Contains`, `Add` and `this[object key]` set accessor.
* Implementations of `ICollection<T>` with WAI `Add`.
* Implementations of `IList` with WAI `Add`.
* `Queue<T>`
* `Stack<T>`
* `ReadOnlyDictionary<TKey, TValue>`
* `ReadOnlyCollection<T>`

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
<?xml version="1.0" encoding="utf-8"?>
<xml>
    <List.-string->
        <li>One</li>
        <li>Two</li>
    </List.-string->

    <Array1.-int->
        <li>1</li>
        <li>2</li>
    </Array1.-int->

    <Dictionary.-string_int->
        <li>
            <Key>One</Key>
            <Value>1</Key>
        </li>
        <li>
            <Key>Two</Key>
            <Value>2</Key>
        </li>
    </Dictionary.-string_int->
</xml>
```

## Customizing collections

You can customize the behaviour of a collection type using the `XCollection<T>` component. This is the base class for all the `XTypeComponent<T>` objects that manage collection behaviour. Retrieve the component using the extension method `XType<T>.Collection<T>()`.

### Element names

To change the element name of collection elements from `li` to something else:

```csharp
XDomain.Global.Reflect<MyCollectionType>().Collection()
    .ItemName = "MyItemElementName";
```

This would affect only the type `MyCollectionType`. To make the same change apply globally to all collections, you would edit the same property of the `XMachineComponent` called `XAutoCollections`:

```csharp
XComponents.Component<XAutoCollections>()
    .ItemName = "MyItemElementName";
```

Like all components, you can disable or remove the `XAutoCollections` and `XCollection<T>` components if you want to handle collection-like code on your own.

### Items as elements

```csharp
XDomain.Global.Reflect<MyCollectionType>().Collection()
    .ItemsAsElements = true;
```

The above call will disable element wrapping for a collection type, similar to applying `[XmlElement]` to a property. This is mainly an aesthetic choice. For example:

```csharp
XDomain.Global.Reflect<object[]>().Collection()
    .ItemsAsElements = true;

XmlTools.WriteToElements(
    new object[] { new MyTypeA(), new MyTypeB() }, 
    "MyFile.xml");
```

Would strip out the `<li>` elements, producing:

```xml
<?xml version="1.0" encoding="utf-8"?>
<xml>
    <Array1.-object->
        <MyTypeA>
            <!-- MyTypeA's XML -->
        </MyTypeA>
        <MyTypeB>
            <!-- MyTypeB's XML -->
        </MyTypeB>
    </Array1.-object->
</xml>
```

### Dictionary entries

The types `System.Collections.Generic.KeyValuePair<TKey, TValue>` and `System.Collections.DictionaryEntry` will automatically be serialized as a pair of elements: `<Key>` and `<Value>`. You may customize the names of these elements like so:

```csharp
XComponents.Component<XAutoCollections>().KeyName = "MyDictionaryKeyName";
XComponents.Component<XAutoCollections>().ValueName = "MyDictionaryValueName";
```

### Special collection properties

For commonly-used collections, XMachine supports serialization with some of their special readonly properties.

* `Dictionary<TKey, TValue>` may be serialized with its `Comparer` property as long as the `Comparer` is a publicly visible type.