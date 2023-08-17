Use the powerful `Dump()` method to dump almost any object to the results console.

```csharp
"some text".Dump();
new MyClass().Dump();
Persons.Where(p => p.Age > 30).Dump();
```

The `Dump()` method has an optional `title` parameter that when passed will show a specified title text above the output.

```csharp
Persons.Where(p => p.Age > 30).Dump("Persons above the age of 30");
```

## Settings

### Serialization Depth
When dumping objects there is a limit on how deep the serialization will go. This setting can be configured in <kbd><kbd>Settings</kbd> > <kbd>Results</kbd> > <kbd>Serialization</kbd> > <kbd>Max Depth</kbd></kbd>.

### Collection Length
When dumping collections there is a limit on how many items from the collection will be serialized. This setting can be configured in <kbd><kbd>Settings</kbd> > <kbd>Results</kbd> > <kbd>Serialization</kbd> > <kbd>Max Collection Length</kbd></kbd>.

> Setting these properties too high might cause performance problems.


## `Span<T>` and `ReadOnlySpan<T>`
Dumping `Span<T>` and `ReadOnlySpan<T>` values only works if the Span is the value being dumped. If the Span is instead a nested value inside a collection or object, only basic info about the Span will be rendered.

```csharp
var span = new Span<byte>();
span.Dump(); // will show Span contents

var myObject = new MyObject
{
    SpanProperty = new Span<byte>() // will show basic info about this Span
}.Dump();
```

## Customizing `Dump()`

While this is **not** implemented yet, the plan is to give users the ability to customize how certain objects are serialized as well as controlling the styling of the output pane.