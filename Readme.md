# PiDbOrm

A lightweight, extensible ORM built on top of ADO.NET. Designed for performance, control, and clean architecture.

PiDbOrm is a modular Object Relational Mapper inspired by modern ORMs like Entity Framework Core but built directly on top of ADO.NET to provide maximum control, performance, and extensibility.

It focuses on:

-   Reflection-based entity mapping
-   Change tracking
-   Provider-based architecture
-   Expression tree support (planned)
-   Stored-procedure-first support (optional mode)
-   Multi-database extensibility

------------------------------------------------------------------------

## Why PiDbOrm?

Most ORMs abstract too much. PiDbOrm is built for developers who:

-   Want control over generated SQL
-   Prefer performance-focused architecture
-   Use database-first or stored procedure-based systems
-   Need extensibility for multi-tenant systems
-   Want to understand how ORMs work internally

PiDbOrm is not just a tool. It is a framework you can extend.

------------------------------------------------------------------------

## Architecture Overview

PiDbOrm follows a clean modular architecture.

    PiDbOrm.sln
    │
    ├── PiDbOrm.Abstractions
    ├── PiDbOrm.Core
    ├── PiDbOrm.Expressions
    ├── PiDbOrm.SqlServer
    ├── PiDbOrm.Tests
    └── PiDbOrm.SampleApp

------------------------------------------------------------------------

## Project Breakdown

### PiDbOrm.Abstractions

Contains:

-   Interfaces
-   Contracts
-   EntityState enum
-   Base abstractions

### PiDbOrm.Core

Contains:

-   PiDbContext
-   PiDbSet`<T>`{=html}
-   ChangeTracker
-   Entity mapping engine
-   SQL builder
-   Reflection utilities

This is the heart of the ORM.

### PiDbOrm.Expressions

Contains:

-   Expression tree parsing
-   LINQ to SQL translation
-   ExpressionVisitor implementations

Planned support:

``` csharp
context.Users
       .Where(x => x.Age > 18)
       .ToList();
```

### PiDbOrm.SqlServer

Database provider implementation.

-   SQL Server query generation
-   Parameter handling
-   Identity handling
-   Transactions

Future providers:

-   PostgreSQL
-   MySQL
-   SQLite

### PiDbOrm.Tests

Unit tests for:

-   Mapping
-   SQL generation
-   Change tracking
-   Expression translation

------------------------------------------------------------------------

## Getting Started

### Installation (Planned NuGet Package)

``` bash
dotnet add package PiDbOrm
```

### Create Entity

``` csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}
```

### Create DbContext

``` csharp
public class AppDbContext : PiDbContext
{
    public AppDbContext(string connectionString)
        : base(connectionString)
    {
    }

    public PiDbSet<User> Users => Set<User>();
}
```

### Query Data

``` csharp
var context = new AppDbContext(connectionString);

var users = context.Users.ToList();
```

### Insert Data

``` csharp
var user = new User
{
    Name = "Adarsh",
    Age = 25
};

context.Users.Add(user);
context.SaveChanges();
```

------------------------------------------------------------------------

## Core Concepts

### DbContext

Manages:

-   Connection lifecycle
-   Change tracking
-   Transactions
-   SaveChanges pipeline

### DbSet`<T>`{=html}

Represents a table.

Provides:

-   ToList()
-   Add()
-   Remove()
-   Update()
-   Where() (planned)

### Change Tracking

Tracks entity states:

-   Added
-   Modified
-   Deleted
-   Unchanged

SaveChanges generates SQL dynamically based on tracked state.

### Reflection-Based Mapping

PiDbOrm maps:

SqlDataReader to Entity

Using reflection for dynamic property binding.

### Expression Parsing (Planned)

Supports translating:

``` csharp
x => x.Age > 18
```

Into:

``` sql
WHERE Age > 18
```

Using expression trees.

------------------------------------------------------------------------

## Performance Philosophy

Unlike heavy ORMs:

-   No hidden query generation
-   No implicit lazy loading unless enabled
-   Minimal abstraction over ADO.NET
-   Explicit SQL generation layer

Inspired by performance-first libraries like Dapper while retaining tracking capabilities similar to Entity Framework Core.

------------------------------------------------------------------------

## Future Roadmap

### Phase 1

-   Basic SELECT
-   INSERT
-   UPDATE
-   DELETE
-   Change tracking

### Phase 2

-   Expression-based Where()
-   Parameterized query builder
-   Async support

### Phase 3

-   Relationship handling
-   Include()
-   Lazy loading
-   Transactions API

### Phase 4

-   Migrations engine
-   Multi-tenant support
-   Query caching
-   Compiled queries

------------------------------------------------------------------------

## Design Principles

-   Convention over configuration
-   Provider-based architecture
-   Clean separation of concerns
-   Extensible pipeline
-   Framework-grade code structure

------------------------------------------------------------------------

## Target Use Cases

-   Database-first applications
-   Stored procedure-heavy systems
-   Clean Architecture projects
-   High-performance APIs
-   Multi-tenant SaaS platforms

------------------------------------------------------------------------

## Contributing

Contributions are welcome.

If you would like to:

-   Improve expression parsing
-   Add database providers
-   Optimize SQL generation
-   Improve performance

Open an issue or submit a pull request.

------------------------------------------------------------------------

## License

MIT License

------------------------------------------------------------------------

## Author

Created by Adarsh Chaunal
