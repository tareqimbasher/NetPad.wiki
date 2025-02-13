## Connections

A data connection is a access layer to a data source. A data source can be a database, file, network...etc. The only data source currently implemented in NetPad is databases.

Connections code can be found in `NetPad.Runtime > Data`. Code in this folder is not tied to any specific data source implementation, so you will find types like `DataConnection` and `DatabaseConnection`.

Entity Framework Core driven database connection implementation are in `NetPad.Apps.Common > Data`. This split in locations is remnant of early decisions to isolate dependencies. I'd like to move that into its own place as an "EF driver."