# Carbunql.Postgres
Carbunql.Postgres is a type-safe select query builder.

## Features
- You can write SQL using C# syntax.
- No DBMS execution environment is required.
- Can be used in conjunction with SQL parser library Carbunql.

## Constraints
- The generated SQL statements are assumed to be executed in Postgres.
- Only select queries can be written.
- Table definition classes must be handwritten.

## Getting started
Preparing nuget package