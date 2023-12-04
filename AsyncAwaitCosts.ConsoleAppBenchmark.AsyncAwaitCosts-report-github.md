```

BenchmarkDotNet v0.13.10, Ubuntu 22.04.3 LTS (Jammy Jellyfish)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 8.0.100
  [Host]            : .NET Core 2.2.7 (CoreCLR 4.6.28008.02, CoreFX 4.6.28008.03), X64 RyuJIT AVX2
  ShortRun-.NET 8.0 : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2

Job=ShortRun-.NET 8.0  Runtime=.NET 8.0  IterationCount=3  
LaunchCount=1  WarmupCount=3  

```
| Method                       | N   | Mean          | Error         | StdDev     | Ratio  | RatioSD | Gen0   | Allocated | Alloc Ratio |
|----------------------------- |---- |--------------:|--------------:|-----------:|-------:|--------:|-------:|----------:|------------:|
| **ReturnAwaitedTask**            | **20**  |  **16,611.58 ns** | **15,604.072 ns** | **855.312 ns** | **187.96** |    **9.99** | **0.0610** |    **5552 B** |          **NA** |
| ReturnDoubleAwaitedTask      | 20  |  20,359.22 ns | 14,010.377 ns | 767.956 ns | 230.35 |    8.75 | 0.0916 |    7634 B |          NA |
| ReturnDoubleTaskWithoutAwait | 20  |  11,305.49 ns |  5,402.995 ns | 296.156 ns | 127.91 |    3.21 | 0.0305 |    3472 B |          NA |
| ReturnTaskWithoutAwait       | 20  |  10,467.80 ns | 10,697.192 ns | 586.349 ns | 118.43 |    6.45 | 0.0305 |    3472 B |          NA |
| ReturnTaskFromResult         | 20  |     328.22 ns |      4.699 ns |   0.258 ns |   3.71 |    0.01 | 0.0176 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | 20  |     496.36 ns |    165.898 ns |   9.093 ns |   5.62 |    0.09 | 0.0172 |    1512 B |          NA |
| For                          | 20  |      88.38 ns |      2.620 ns |   0.144 ns |   1.00 |    0.00 |      - |         - |          NA |
|                              |     |               |               |            |        |         |        |           |             |
| **ReturnAwaitedTask**            | **200** | **157,727.38 ns** | **12,398.948 ns** | **679.628 ns** |  **98.01** |    **0.81** | **0.4883** |   **54573 B** |          **NA** |
| ReturnDoubleAwaitedTask      | 200 | 188,632.29 ns | 13,471.884 ns | 738.439 ns | 117.21 |    1.50 | 0.7324 |   75370 B |          NA |
| ReturnDoubleTaskWithoutAwait | 200 | 101,751.96 ns | 13,396.251 ns | 734.294 ns |  63.23 |    1.08 |      - |   33776 B |          NA |
| ReturnTaskWithoutAwait       | 200 |  98,923.20 ns | 16,253.728 ns | 890.922 ns |  61.47 |    1.02 | 0.3662 |   33776 B |          NA |
| ReturnTaskFromResult         | 200 |   3,559.81 ns |    607.285 ns |  33.287 ns |   2.21 |    0.02 | 0.1717 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | 200 |   5,118.87 ns |    536.883 ns |  29.428 ns |   3.18 |    0.05 | 0.1678 |   14472 B |          NA |
| For                          | 200 |   1,609.42 ns |    298.865 ns |  16.382 ns |   1.00 |    0.00 |      - |         - |          NA |
