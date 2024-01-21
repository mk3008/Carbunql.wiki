You can add a join expression to FromClause.

# Join

After setting the table name as the first argument of the Join clause, use method chaining to call the As method and set the alias name. Furthermore, use method chaining to call the On method and set the binding expression. The return type is SelectableTable.

Because SelectableTables are often used for column selections, join expressions, search conditions, etc., it is recommended that the variable name be the same as the table alias.

There are several ways to write the On method. If the column names used in the join condition are exactly the same in the join source and destination tables, you can express the join expression by simply specifying the join source table and column name.

Inner, Left, Right, and Cross types of bond expressions are supported. A join expression is not required only for cross joins.

```cs
using System;
using Carbunql;
using Carbunql.Building;
                    
public class Program
{
    public static void Main()
    {
        var sq = new SelectQuery();
        var (f, a) = sq.From("table_a").As("a");
        var b = f.InnerJoin("table_b").As("b").On(a, "a_id");
        sq.SelectAll();
        Console.WriteLine(sq.ToText());                                
    }
}
```

# On

It is possible to write complex conditions in a join expression. However, most of the cases are very simple, such as column names being the same, so it is possible to omit frequently occurring patterns.

## Same column name

Specify the table and column name to be joined.

```cs
using System;
using Carbunql;
using Carbunql.Building;
                    
public class Program
{
    public static void Main()
    {
        var sq = new SelectQuery();
        var (f, a) = sq.From("table_a").As("a");
        var b = f.InnerJoin("table_b").As("b").On(a, "a_id");
        sq.SelectAll();
        Console.WriteLine(sq.ToText());                                
    }
}
```

```sql
SELECT
    *
FROM
    table_a AS a
    INNER JOIN table_b AS b ON a.a_id = b.a_id
```

## Same column name(Composite key)

Even if there are multiple columns, if the column names are the same, it is possible to specify the columns as an array.

```cs
using System;
using Carbunql;
using Carbunql.Building;
                    
public class Program
{
    public static void Main()
    {
        var sq = new SelectQuery();
        var (f, a) = sq.From("table_a").As("a");
        var b = f.InnerJoin("table_b").As("b").On(a, new[] { "a_id", "a_sub_id" });
        sq.SelectAll();
        Console.WriteLine(sq.ToText());                        
    }
}
```

```sql
SELECT
    *
FROM
    table_a AS a
    INNER JOIN table_b AS b ON a.a_id = b.a_id AND a.a_sub_id = b.a_sub_id
```

## Custom

It also supports writing complex conditions, such as column names not being the same, or a combination of column expressions and other mathematical expressions.

The join destination table can be obtained using "x.Table".

```cs
using System;
using Carbunql;
using Carbunql.Building;
using Carbunql.Values;
                    
public class Program
{
    public static void Main()
    {
        var sq = new SelectQuery();
        var (f, a) = sq.From("table_a").As("a");
        var b = f.InnerJoin("table_b").As("b").On(x =>
        {
            x.Condition(new ColumnValue(a, "id").Equal(new ColumnValue(x.Table, "a_id")));
            x.Condition(new ColumnValue(a, "sub_id").Equal(new ColumnValue(x.Table, "a_sub_id")));
        });
        sq.SelectAll();
        Console.WriteLine(sq.ToText());
    }
}
```

```sql
SELECT
    *
FROM
    table_a AS a
    INNER JOIN table_b AS b ON a.id = b.a_id AND a.sub_id = b.a_sub_id
```


