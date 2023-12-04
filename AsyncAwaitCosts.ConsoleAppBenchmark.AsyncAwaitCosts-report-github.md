```

BenchmarkDotNet v0.13.10, Ubuntu 22.04.3 LTS (Jammy Jellyfish)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 8.0.100
  [Host]            : .NET Core 2.2.7 (CoreCLR 4.6.28008.02, CoreFX 4.6.28008.03), X64 RyuJIT AVX2
  ShortRun-.NET 8.0 : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2

Job=ShortRun-.NET 8.0  Runtime=.NET 8.0  IterationCount=3  
LaunchCount=1  WarmupCount=3  

```
| Method                       | N   | Mean          | Error         | StdDev       | Ratio  | RatioSD | Gen0   | Allocated | Alloc Ratio |
|----------------------------- |---- |--------------:|--------------:|-------------:|-------:|--------:|-------:|----------:|------------:|
| **ReturnAwaitedTask**            | **20**  |  **16,346.09 ns** |  **9,764.191 ns** |   **535.208 ns** | **184.59** |    **6.40** | **0.0610** |    **5552 B** |          **NA** |
| ReturnDoubleAwaitedTask      | 20  |  19,530.56 ns |  7,480.883 ns |   410.052 ns | 220.53 |    4.05 | 0.0916 |    7636 B |          NA |
| ReturnDoubleTaskWithoutAwait | 20  |  10,771.97 ns | 20,268.612 ns | 1,110.991 ns | 121.61 |   12.21 |      - |    3472 B |          NA |
| ReturnTaskWithoutAwait       | 20  |  10,685.61 ns | 15,392.508 ns |   843.715 ns | 120.67 |    9.76 | 0.0305 |    3472 B |          NA |
| ReturnTaskFromResult         | 20  |     329.73 ns |     78.082 ns |     4.280 ns |   3.72 |    0.04 | 0.0176 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | 20  |     544.47 ns |     63.975 ns |     3.507 ns |   6.15 |    0.03 | 0.0172 |    1512 B |          NA |
| For                          | 20  |      88.56 ns |      4.348 ns |     0.238 ns |   1.00 |    0.00 |      - |         - |          NA |
|                              |     |               |               |              |        |         |        |           |             |
| **ReturnAwaitedTask**            | **200** | **157,575.49 ns** | **43,944.231 ns** | **2,408.732 ns** |  **97.76** |    **1.79** | **0.4883** |   **54572 B** |          **NA** |
| ReturnDoubleAwaitedTask      | 200 | 187,582.63 ns | 42,767.927 ns | 2,344.254 ns | 116.37 |    1.01 | 0.7324 |   75371 B |          NA |
| ReturnDoubleTaskWithoutAwait | 200 |  96,851.93 ns | 14,201.155 ns |   778.413 ns |  60.09 |    0.51 | 0.3662 |   33776 B |          NA |
| ReturnTaskWithoutAwait       | 200 |  96,542.03 ns |  3,164.101 ns |   173.435 ns |  59.90 |    0.31 | 0.3662 |   33776 B |          NA |
| ReturnTaskFromResult         | 200 |   3,632.40 ns |  1,499.349 ns |    82.184 ns |   2.25 |    0.06 | 0.1678 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | 200 |   5,307.43 ns |    369.843 ns |    20.272 ns |   3.29 |    0.02 | 0.1678 |   14472 B |          NA |
| For                          | 200 |   1,611.86 ns |    112.003 ns |     6.139 ns |   1.00 |    0.00 |      - |         - |          NA |
