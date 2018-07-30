# Copypaste Example

*Please* remember that there's a lot more documented then there is here! You can explore using intellisense if you want, but I recommend you read the documentation.

```csharp
using(IDatabase db = Database.FromFile("mystring.db")) {
	db.Insert("hello", "Hello, World!");

	foreach (var i in db)
		Console.WriteLine(i);

	var pair = db.Get("hello");
	db.OverwriteValue(pair, "Goodbye, World!");

	foreach (var i in db)
		Console.WriteLine(i);

	db.InsertRange(new KeyValuePair<string, string>[] {
		new KeyValuePair<string, string>("test1", "Value for 1!"),
		new KeyValuePair<string, string>("test2", "Value for 2!"),
		new KeyValuePair<string, string>("test3", "Value for 3!"),
	});

	foreach(var i in db) {
		Console.WriteLine(i);
		Console.WriteLine($"Index's Type: {i.Index.GetTypeOf()}");
		Console.WriteLine($"Value's Type: {i.Index.GetTypeOf()}");
		Console.WriteLine($"Index as a byte array: {i.Index.GetAs<byte[]>()}");
		Console.WriteLine($"Value as a byte array: {i.Value.GetAs<byte[]>()}");
	}
}

Console.ReadLine();
```