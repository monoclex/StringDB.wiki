See [StringDB.Benchmarks](https://github.com/SirJosh3917/StringDB/tree/master/StringDB.Benchmarks) for how it's all calculated, but here's the results:

```
                               Method |          Mean |         Error |        StdDev |
------------------------------------- |--------------:|--------------:|--------------:|
                     InsertRangeItems | 195,432.78 us | 2,723.7507 us | 2,547.7979 us | // Time to insert 10,000 items by calling InsertRange
                    SingleInsertItems | 212,386.97 us | 1,795.3837 us | 1,679.4029 us | // Time to insert 10,000 items by using a foreach loop and calling Insert every time
                      OverwriteValues | 239,823.59 us | 3,559.7038 us | 2,972.5136 us | // Time to overwrite all 10,000 items with a new value
                      GetValueOfFirst |      14.15 us |     0.2977 us |     0.5946 us | // Time to get the very first item in the database
                     GetValueOfMiddle |     645.72 us |    13.7221 us |    16.8520 us | // Time to get the item in the middle of the database
                        GetValueOfEnd |   1,293.87 us |    19.3622 us |    18.1114 us | // Time to get the very last item in the database
             IterateThroughEveryEntry |   1,215.84 us |    20.9416 us |    19.5888 us | // Time to iterate over all 10,000 items
 IterateThroughEveryEntryAndReadValue |  80,286.72 us | 1,296.4636 us | 1,149.2811 us | // Time to iterate over every entry and read the value
                    CleanFromDatabase | 271,034.20 us | 2,572.4077 us | 2,280.3722 us | // Time taken to clean the database by using CleanFrom
                      CleanToDatabase | 273,639.33 us | 2,416.1224 us | 2,260.0421 us | // Time taken to clean the database by using CleanTo

1,000 us = 1 ms
1,000 ms = 1 s

1,000,000 us = 1 s