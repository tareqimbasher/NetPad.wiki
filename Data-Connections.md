Data connections are a way to add data source that can be accessed easily in a script. Data connections were designed to support a wide variety of data sources like databases, Excel files, flat files...etc. While more will be added soon, NetPad currently only supports database connections and for these providers only:

* Microsoft SQL Server
* PostgreSQL

:computer_mouse: To add a connection, click the `+` icon in the <kbd>Connections</kbd> explorer pane. Clicking <kbd>Save</kbd> once you're done will save the connection and scaffold it, making it ready to use in any of your scripts.

:computer_mouse: To use a connection, drag and drop it to a script, or use the <kbd>Connections</kbd> dropdown in the toolbar to select the connection. Alternatively, you can right-click a connection and select <kbd>Use in Current script</kbd>.

> :bulb: **Requirement** 
> You need to have the `dotnet-ef` tool installed to use this feature:
> ```shell
> dotnet tool install --global dotnet-ef
> ```
> You need version >= 5

## Data Context

When a database connection is assigned on a script, NetPad scaffolds the data source using the Entity Framework Core dotnet tool (`dotnet-ef`) and generates a `DbContext` that can be accessed directly in the script using the `DataContext` property:

```csharp
DataContext.AspNetRoles.Where(...).Dump();
DataContext.AspNetRoles.Add(...);
DataContext.SaveChanges();
```

You can also access `DbContext` properties and methods directly without going through the `DataContext` property:

```csharp
AspNetRoles.Where(...).Dump();
AspNetRoles.Add(...);
SaveChanges();
```

## Configuring the `DbContext`

The script program inherits from `DbContext` so you can override and configure the generated `DbContext` as you see fit:

```csharp
var role = AspNetRoles.First(...);

role.Name = "NewRoleName";

SaveChanges();

public partial class Program
{
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
    }

    public override int SaveChanges(bool acceptAllChangesOnSuccess)
    {
        return base.SaveChanges(acceptAllChangesOnSuccess);
    }

    public override Task<int> SaveChangesAsync(bool acceptAllChangesOnSuccess, CancellationToken cancellationToken = default)
    {
        return base.SaveChangesAsync(acceptAllChangesOnSuccess, cancellationToken);
    }
}
```

> :bulb: **Note**
> 
> Since scripts are Top-Level Statements, they run in a static context. That means you cannot directly override `DbContext` methods. Instead use the partial class to override the methods you want as shown in the example above.