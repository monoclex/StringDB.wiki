# Database Creation

There are two ways to create a database - by using the `FromStream` and `FromFile` functions.

## FromFile

`FromFile` simply opens a `FileStream` with the file name and tells the stream to be disposed when the database is disposed.
An example of replicating what it does using `FromStream` is as follows:

```csharp
var db = Database.FromFile("my.db");
    
// can translate exactly into
    
var db = Database.FromStream(File.Open("my.db", FileMode.OpenOrCreate), true);
```

## FromStream

`FromStream` takes an input `Stream`, and a boolean of whether or not it should be disposed on the disposing of the `IDatabase`.

```csharp
// the MemoryStream will NOT be disposed in the following example:
    
using(var db = Database.FromStream(new MemoryStream(), false)) {
        
}
    
// the MemoryStream will be disposed in the following example:
    
using(var db = Database.FromStream(new MemoryStream(), true)) {
        
}
```