Cleaning your database is an important thing to do to help keep your database performing top notch. The excess buildup of OverwriteValues and single Inserts ( or multiple InsertRanges ) can affect the performance, and file size. To combat this, use the CleanFrom / CleanTo feature.

`x.CleanFrom(y)`

This will take database y, iterate over all of it's contents, and dump them into database x with one swoop. It performs an InsertRange on all of the contents of the original database - without dumping the database into RAM.

`x.CleanTo(y)`

This will take database x, iterate over all of it's contents, and dump them into database y with one swoop. It performs an InsertRange on all of the contents of the original database - without dumping the database into RAM.