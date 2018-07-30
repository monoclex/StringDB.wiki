# Threadsafe Database

*DISCLAIMER:* using a Threadsafe `Database` will cause major performance overhead. Use the regular `Database` whenever possible, and as a workaround, consider [TimedQuery]() to offload `StringDB` reads/writes to another synchronous thread for maximum performance.

To make your database ThreadSafe, simply call the `MakeThreadSafe()` function. This doesn't change how the database works itself, but it will replace the internal `Reader` and `Writer` to `lock` on an object before performing any actions - the overhead of this `lock` function is high, hence the disclaimer.

```csharp
    using(var db = Database.FromStream(new MemoryStream(), true)) {
        db.MakeThreadSafe();
        
        System.Threading.Tasks.Parallel.For(0, 1_000_000, (i) => db.Insert(i.ToString(), "_"));
    }
```