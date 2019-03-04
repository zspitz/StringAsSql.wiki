<table>
  <tr>
    <th>In order to execute a statment...</th>
    <th>Use this method on `SqlString`</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>... without returning records</td>
    <td><pre>.Execute</pre></td>
    <td><pre lang="csharp">"UPDATE Persons SET LastName = NULL"
    .AsSql()
    .Execute();</pre></td>
  </tr>
  <tr>
    <td>... and return a scalar value</td>
    <td><pre>.ToScalar</pre></td>
    <td><pre lang="csharp">"SELECT COUNT(*) FROM Persons"
    .AsSql()
    .ToScalar&lt;int&gt;();</pre></td>
  </tr>
  <tr>
    <td>... and return one or more objects (of a named or anonymous type)</td>
    <td><pre>.ToList</pre></td>
    <td><pre lang="csharp">"SELECT * FROM Persons"
    .AsSql()
    .ToList&lt;Person&gt;();</pre><br>&nbsp;&nbsp;&nbsp;&nbsp;or<br><pre lang="csharp">"SELECT * FROM Persons"
    .AsSql()
    .ToList(new {LastName = "", FirstName = ""});</pre></td>
  </tr>
  <tr>
    <td>... and return a `DataTable`</td>
    <td><pre>.ToDataTable</pre></td>
    <td><pre lang="csharp">"SELECT * FROM Persons"
    .AsSql()
    .ToDataTable();</pre></td>
  </tr>
  <tr>
    <td>... and immediately iterate over the results without storing them in memory</td>
    <td><pre>.WithRows</pre></td>
    <td><pre lang="csharp">"SELECT * FROM Persons"
    .AsSql()
    .WithRows(
      row =&gt; Console.WriteLine(row["LastName"])
    );</pre></td>
  </tr>
</table>