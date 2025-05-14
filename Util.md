NetPad has a `Util` class that you can use in your scripts.

### Properties

```csharp
Util.Script.Dump();
Util.Environment.Dump();
Util.Stopwatch.Elapsed.Dump();
```

### Cache

```csharp
var albums = Util.Cache.GetOrAdd("albums", Albums.ToArray());
```

Inspect the rest of `Util.Cache` methods in your editor; they are documented.

### Open

```csharp
Util.OpenFile("/path/img.png");
Util.OpenDirectory("/path/dir");
Util.OpenUrl("https://github.com");
```

### Dump

```csharp
Util.Dump<T>(
    T? o, 
    string? title = null, 
    string? css = null, 
    string? code = null, 
    int? clear = null);

Util.DumpCode("<h1>Hello</h1>");
```

### Host Lifecycle

```csharp
Util.RestartHostOnEveryRun = false;
Util.Terminate();
```