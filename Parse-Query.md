It supports two types of selection queries: Values queries.

# SelectQuery

To objectify a select query, use the constructor of the SelectQuery class.

```cs
using System;
using Carbunql;
                    
public class Program
{
    public static void Main()
    {
        var sq = new SelectQuery("select * from table_a as a");
        Console.WriteLine(sq.ToText());
    }
}
```

You can also write it as below, but the result will be exactly the same.

```cs
using System;
using Carbunql;
using Carbunql.Analysis;
                    
public class Program
{
    public static void Main()
    {
        SelectQuery sq = SelectQueryParser.Parse("select * from table_a as a");
        Console.WriteLine(sq.ToText());
    }
}
```

# ValuesQuery

Queries without column names are parsed using ValuesQueryParser.

```cs
using System;
using Carbunql;
using Carbunql.Analysis;
                    
public class Program
{
    public static void Main()
    {
        ValuesQuery vq = ValuesQueryParser.Parse("values (1, 2, 3), (4, 5, 6)");
        Console.WriteLine(vq.ToText());
    }
}
```

# IReadQuery

If you are unsure whether to use SelectQuery or ValuesQuery, use QueryParser.Parse. Automatically detect and parse.

However, the return value is of IReadQuery type, which is not convenient to use as is. Please use by casting to SelectQuery or ValuesQuery.

```cs
using System;
using Carbunql;
using Carbunql.Analysis;
                    
public class Program
{
    public static void Main()
    {
        var q = QueryParser.Parse("values (1, 2, 3), (4, 5, 6)");
        if (q.GetSelectClause() == null ){
            var vq = (ValuesQuery)q;
            Console.WriteLine(vq.ToText());
        }
        else{
            var sq = (SelectQuery)q;
            Console.WriteLine(sq.ToText());
        }
    }
}
```

