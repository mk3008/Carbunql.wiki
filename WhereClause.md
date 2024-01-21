You can set search conditions in the Where clause. Exists statements can be used from simple equality conditions.

## Where

Frequently used symbols have dedicated functions. An equal sign is Equal, an inequality sign is NotEqual, etc.

The Where clause can be specified multiple times. In this case, it will be added using an AND condition.

Also, the content that can be written is the same as the Custom join expression in the Join clause. You can also use the ToGroup method.

```
using System;
using System.Linq;
using Carbunql;
using Carbunql.Building;

public class Program
{
    public static void Main()
    {
        var sq = new SelectQuery();
        var (f, a) = sq.From("table_a").As("a");
        sq.SelectAll();
        sq.Where(a, "a_id").Equal(1);
        sq.Where(a, "a_id").NotEqual(2);
        sq.Where(a, "value").IsNull();
        sq.Where(a, "remarks").IsNotNull();
        Console.WriteLine(sq.ToText());
    }
}
```

```sql
SELECT
    *
FROM
    table_a AS a
WHERE
    a.a_id = 1
    AND a.a_id <> 2
    AND a.value IS null
    AND a.remarks IS NOT null
```