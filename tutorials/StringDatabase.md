# StringDatabase

The `StringDatabase` class provides an extremely simple way to create databases. Recommended for beginners.

## Create an in-memory database

This database is not persistant. It is entirely in memory.

```cs
using(var db = StringDatabase.Create())
{
    db.Insert("init", "Hello, World!");
    Console.WriteLine(db.Get("init"));
}
```

## Create a database that saves to a file

This database is saved to a file.

```cs
using(var db = StringDatabase.Create(File.Open("stringdb.db", FileMode.OpenOrCreate)))
{
    db.Insert("init", "Hello, World!");
    Console.WriteLine(db.Get("init"));
}
```