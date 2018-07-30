# Writer Features

The `Writer` allows you to write data to the `Database`, or change already existing data. A `Database` implements IWriter, so you have all of these features at your finger tips.

## Fill

The `Fill` function is perhaps most useful in benchmarks. If you're trying to fill up a database, it's twice as fast as running a for loop with `Insert`.


	//  Method |       Mean |    Error |   StdDev |
	//-------- |-----------:|---------:|---------:|
	// ForLoop | 1,190.5 ms | 30.36 ms | 28.40 ms |
	//    Fill |   556.7 ms | 10.68 ms | 10.49 ms |
	
	using(var db = Database.FromStream(new MemoryStream(), true)) {
	    db.Fill("index", "value", 2000);
	}

## Insert

The `Insert` function allows you to insert a single item into the database. It's recommended to use `InsertRange` whenever possible, but if you need to, you can always run a single insert.

	using(var db = Database.FromStream(new MemoryStream(), true)) {
	    db.Insert("key", "value attatched to key");
	}

## InsertRange

This function does the bulk of any work for `StringDB` inserting. It's the most efficient storage-space wise *and* performance wise. If you can couple any lonely `Insert`s together, I'd recommend it whenever you can.


	using(var db = Database.FromStream(new MemoryStream(), true)) {
	    db.InsertRange(new KeyValuePair<string, string>[]{
	        new KeyValuePair<string, string>("Hello,", "World!"),
	        new KeyValuePair<string, string>("How", "Are"),
	        new KeyValuePair<string, string>("You", "?"),
	    });
	}

## OverwriteValue

This function will take any existing value and overwrite it. Since `StringDB` is an archival based DB, I *never* expect you to do this, but if you *must*, I've provided the functionality on hand.

	using(var db = Database.FromStream(new MemoryStream(), true)) {
	    db.Insert("key", "value to replace");
	    
	    var repl = db.Get("index");
	    
	    Console.WriteLine($"Old value: {repl.Value.GetAs<string>()}");
	    
	    db.OverwriteValue(repl, "new value");
	    
	    // notice how we don't just use repl again
	    
	    Console.WriteLine($"New value: {db.Get("index").Value.GetAs<string>()}"");
	}

*DISCLAIMER:* Re-using `repl` ( or the `IReaderPair` associated with the replaced value ) can be a headache for you. It'll seem like sometimes it updates, and sometimes it won't. Here's the gist.

Since `StringDB` isn't prepared to handle this functionality, I've simply "layered it on top" of the existing infrastructure. **If the new value is shorter then the old value, the old value gets overwritten**, of which case it would be save to use `repl` ( in the example above, it is safe to do so. ). **If the new value is longer then the old value, the new value gets written to the end of the Stream**, and the IReaderPair's Value would *not* update. I ***never*** recommend re-using the `repl` ( despite the performance degredation that may arise from re-searching the database ).

## TypeHandler<T1> e.t.c methods

If you have multiple `TypeHandler`s defined for a string or something similar, you can mix and match those type handlers by manually specifying them there. If you don't choose to specify your `TypeHandler`s, the `TypeManager` is contacted to retrieve the handler. Therefore, if you attempt to insert an `int` and there are no `TypeHandler`s specified for that `int`, you get a lovely exception.