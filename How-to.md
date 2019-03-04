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
    <td>`.ToScalar`</td>
    <td>`"SELECT COUNT(*) FROM Persons".AsSql().ToScalar&lt;int&gt;();`</td>
  </tr>
  <tr>
    <td>... and return one or more objects (of a named or anonymous type)</td>
    <td>`.ToList`</td>
    <td>`"SELECT * FROM Persons".ToList&lt;Person&gt;();`&lt;br&gt;&amp;nbsp;&amp;nbsp;&amp;nbsp;&amp;nbsp;or&lt;br&gt; `"SELECT * FROM Persons".ToList(new {LastName = "", FirstName = ""});`</td>
  </tr>
  <tr>
    <td>... and return a `DataTable`</td>
    <td>`.ToDataTable`</td>
    <td>`"SELECT * FROM Persons".AsSql().ToDataTable();`</td>
  </tr>
  <tr>
    <td>... and iterate over the results without storing them in memory</td>
    <td>`.WithRows`</td>
    <td>`"SELECT * FROM Persons".WithRows(row =&gt; Console.WriteLine(row["LastName"]));`</td>
  </tr>
</table>