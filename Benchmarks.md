``` ini

BenchmarkDotNet=v0.10.14, OS=Windows 8.1 (6.3.9600.0)
AMD FX(tm)-8350 Eight-Core Processor, 1 CPU, 8 logical and 4 physical cores
Frequency=3919446 Hz, Resolution=255.1381 ns, Timer=TSC
.NET Core SDK=2.1.300
  [Host]     : .NET Core 2.1.0 (CoreCLR 4.6.26515.07, CoreFX 4.6.26515.06), 64bit RyuJIT
  DefaultJob : .NET Core 2.1.0 (CoreCLR 4.6.26515.07, CoreFX 4.6.26515.06), 64bit RyuJIT


```

For 10,000 randomly generated items

|                               Method |          Mean |         Error |        StdDev |        Median |
|------------------------------------- |--------------:|--------------:|--------------:|--------------:|
|                     InsertRangeItems |  10,843.86 us |   329.1471 us |   960.1374 us |  10,521.85 us |
|                    SingleInsertItems | 206,488.51 us | 1,912.0630 us | 1,788.5448 us | 206,917.40 us |
|                      OverwriteValues | 169,087.83 us | 2,003.6287 us | 1,874.1953 us | 168,791.79 us |
|             IterateThroughEveryEntry |   1,335.95 us |    19.0998 us |    16.9314 us |   1,332.99 us |
| IterateThroughEveryEntryAndReadValue |  51,573.42 us |   639.1512 us |   597.8623 us |  51,760.93 us |
|                      GetValueOfFirst |      15.86 us |     0.3126 us |     0.2924 us |      15.78 us |
|                     GetValueOfMiddle |  22,351.33 us |   432.6538 us |   404.7046 us |  22,203.50 us |
|                        GetValueOfEnd |  43,928.71 us |   628.3733 us |   587.7808 us |  44,036.82 us |
|                    CleanFromDatabase | 234,400.98 us | 2,056.4290 us | 1,923.5848 us | 234,725.15 us |
|                      CleanToDatabase | 235,812.67 us | 1,605.0913 us | 1,501.4032 us | 236,129.98 us |
