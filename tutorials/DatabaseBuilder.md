# DatabaseBuilder

The `DatabaseBuilder` is a class that allows you to have easy access to all of the database providers you can use.

## The in-memory Provider

```cs
IDatabase<string, int> db = new DatabaseBuilder()
    .UseMemoryDatabase<string, int>();
```

## The IODatabase Provider

```cs
IDatabase<byte[], byte[]> db = new DatabaseBuilder()
    .UseIODatabase((builder) => builder.UseStringDB(StringDBVersions.v10_0_0, new MemoryStream()));
```