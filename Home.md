# Basic usage

First, set the global `ConnectionFactory` property, which will return a new connection on which to execute the SQL statement.
```csharp
// using static StringAsSql
string connectionString = /* ... */;
ConnectionFactory = () => new OleDbConnection(connectionString);
```

 (You can also [reuse the connection](connection-reuse.md), or [explicitly pass in the connection](explicitly-passing-the-connection.md).)

 Then, you can execute multiple SQL statements:

1. Wrap the string containing the SQL statement (or other provider-specific `CommandText`) in an `SqlString` (either using the `AsSql` extension method, or the `SqlString` constructor).

   * Optionally, pass in the `System.Data.CommandType`
   * Optionally, pass in one or more objects [which will be used to construct parameters](Constructing-DbParameters-from-objects.md)

2. Call [one of the various `SqlString` methods](how-to.md).

## Example

```csharp
// using StringAsSql
List<Person> persons = "SELECT * FROM Persons WHERE LastName = @last"
    .AsSql(new {last = "Smith"})
    .ToList<Person>();
```

