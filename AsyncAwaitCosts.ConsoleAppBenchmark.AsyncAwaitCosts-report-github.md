```

BenchmarkDotNet v0.13.10, Ubuntu 22.04.3 LTS (Jammy Jellyfish)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 8.0.100
  [Host]                 : .NET Core 2.2.7 (CoreCLR 4.6.28008.02, CoreFX 4.6.28008.03), X64 RyuJIT AVX2
  ShortRun-.NET 5.0      : .NET 5.0.17 (5.0.1722.21314), X64 RyuJIT AVX2
  ShortRun-.NET 6.0      : .NET 6.0.25 (6.0.2523.51912), X64 RyuJIT AVX2
  ShortRun-.NET 7.0      : .NET 7.0.14 (7.0.1423.51910), X64 RyuJIT AVX2
  ShortRun-.NET 8.0      : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2
  ShortRun-.NET Core 2.2 : .NET Core 2.2.7 (CoreCLR 4.6.28008.02, CoreFX 4.6.28008.03), X64 RyuJIT AVX2
  ShortRun-.NET Core 3.1 : .NET Core 3.1.32 (CoreCLR 4.700.22.55902, CoreFX 4.700.22.56512), X64 RyuJIT AVX2

IterationCount=3  LaunchCount=1  WarmupCount=3  

```
| Method                       | Job                    | Runtime       | N   | Mean          | Error          | StdDev       | Ratio  | RatioSD | Gen0    | Allocated | Alloc Ratio |
|----------------------------- |----------------------- |-------------- |---- |--------------:|---------------:|-------------:|-------:|--------:|--------:|----------:|------------:|
| **ReturnAwaitedTask**            | **ShortRun-.NET 5.0**      | **.NET 5.0**      | **20**  |  **30,424.04 ns** |  **17,795.068 ns** |   **975.408 ns** | **201.59** |    **6.73** |  **0.0610** |    **5906 B** |          **NA** |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 5.0      | .NET 5.0      | 20  |  35,389.98 ns |  15,156.481 ns |   830.778 ns | 234.48 |    5.56 |  0.0610 |    8303 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 5.0      | .NET 5.0      | 20  |  22,928.25 ns |   2,740.589 ns |   150.221 ns | 151.92 |    1.39 |  0.0305 |    3494 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 5.0      | .NET 5.0      | 20  |  22,267.70 ns |   7,383.817 ns |   404.732 ns | 147.54 |    2.44 |  0.0305 |    3492 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 5.0      | .NET 5.0      | 20  |     380.20 ns |     139.597 ns |     7.652 ns |   2.52 |    0.06 |  0.0176 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 5.0      | .NET 5.0      | 20  |     691.10 ns |     189.388 ns |    10.381 ns |   4.58 |    0.06 |  0.0172 |    1512 B |          NA |
| For                          | ShortRun-.NET 5.0      | .NET 5.0      | 20  |     150.93 ns |       7.187 ns |     0.394 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET 6.0      | .NET 6.0      | 20  |  17,955.32 ns |   3,475.716 ns |   190.516 ns | 102.88 |    2.43 |  0.0610 |    5888 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 6.0      | .NET 6.0      | 20  |  28,149.19 ns |  22,037.395 ns | 1,207.944 ns | 161.23 |    5.43 |  0.0916 |    8329 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 6.0      | .NET 6.0      | 20  |  11,497.67 ns |   2,107.799 ns |   115.536 ns |  65.87 |    0.90 |  0.0305 |    3488 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 6.0      | .NET 6.0      | 20  |  11,605.26 ns |   2,110.853 ns |   115.703 ns |  66.49 |    0.87 |  0.0305 |    3488 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 6.0      | .NET 6.0      | 20  |     372.05 ns |      48.982 ns |     2.685 ns |   2.13 |    0.04 |  0.0176 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 6.0      | .NET 6.0      | 20  |     660.11 ns |     207.502 ns |    11.374 ns |   3.78 |    0.09 |  0.0172 |    1512 B |          NA |
| For                          | ShortRun-.NET 6.0      | .NET 6.0      | 20  |     174.56 ns |      50.398 ns |     2.762 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET 7.0      | .NET 7.0      | 20  |  19,534.33 ns |   4,292.569 ns |   235.290 ns | 131.56 |    1.51 |  0.0610 |    5889 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 7.0      | .NET 7.0      | 20  |  23,627.14 ns |  12,143.175 ns |   665.608 ns | 159.11 |    3.99 |  0.0916 |    8294 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 7.0      | .NET 7.0      | 20  |  13,163.75 ns |   5,584.204 ns |   306.089 ns |  88.66 |    2.23 |  0.0305 |    3488 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 7.0      | .NET 7.0      | 20  |  13,218.49 ns |   1,842.530 ns |   100.995 ns |  89.02 |    0.39 |  0.0305 |    3488 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 7.0      | .NET 7.0      | 20  |     509.58 ns |     116.198 ns |     6.369 ns |   3.43 |    0.03 |  0.0172 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 7.0      | .NET 7.0      | 20  |     621.49 ns |      30.882 ns |     1.693 ns |   4.19 |    0.02 |  0.0172 |    1512 B |          NA |
| For                          | ShortRun-.NET 7.0      | .NET 7.0      | 20  |     148.49 ns |       8.777 ns |     0.481 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET 8.0      | .NET 8.0      | 20  |  16,538.33 ns |  13,118.727 ns |   719.082 ns | 186.28 |    8.56 |  0.0610 |    5552 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 8.0      | .NET 8.0      | 20  |  20,240.81 ns |  13,321.275 ns |   730.184 ns | 227.96 |    7.91 |  0.0916 |    7636 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 8.0      | .NET 8.0      | 20  |  10,745.14 ns |  11,495.709 ns |   630.119 ns | 121.01 |    6.76 |  0.0305 |    3472 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 8.0      | .NET 8.0      | 20  |  10,414.75 ns |   9,600.451 ns |   526.233 ns | 117.29 |    5.65 |  0.0305 |    3472 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 8.0      | .NET 8.0      | 20  |     326.49 ns |      49.843 ns |     2.732 ns |   3.68 |    0.04 |  0.0176 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 8.0      | .NET 8.0      | 20  |     494.68 ns |     110.897 ns |     6.079 ns |   5.57 |    0.06 |  0.0172 |    1512 B |          NA |
| For                          | ShortRun-.NET 8.0      | .NET 8.0      | 20  |      88.79 ns |       4.447 ns |     0.244 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 20  |  36,200.85 ns |  19,103.629 ns | 1,047.134 ns | 253.80 |    7.28 |  0.9155 |     434 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 20  |  45,442.12 ns |   7,668.096 ns |   420.314 ns | 318.61 |    4.77 |  1.2817 |     566 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 20  |  27,194.60 ns |  35,797.405 ns | 1,962.177 ns | 190.71 |   14.82 |  0.5188 |     297 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 20  |  27,521.70 ns |  20,211.453 ns | 1,107.858 ns | 192.99 |    8.88 |  0.5188 |     305 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 20  |     454.65 ns |      68.835 ns |     3.773 ns |   3.19 |    0.02 |  0.2398 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 20  |     714.84 ns |      23.847 ns |     1.307 ns |   5.01 |    0.03 |  0.2394 |    1512 B |          NA |
| For                          | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 20  |     142.63 ns |      14.853 ns |     0.814 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 20  |  31,560.66 ns |  23,054.878 ns | 1,263.716 ns | 189.39 |   10.64 |  0.0610 |    5893 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 20  |  37,100.11 ns |  11,262.975 ns |   617.362 ns | 222.55 |    5.95 |  0.0610 |    8310 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 20  |  23,613.82 ns |   4,779.402 ns |   261.975 ns | 141.65 |    3.03 |  0.0305 |    3494 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 20  |  23,262.10 ns |   7,897.028 ns |   432.863 ns | 139.58 |    5.51 |  0.0305 |    3498 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 20  |     396.17 ns |      29.418 ns |     1.613 ns |   2.38 |    0.06 |  0.0176 |    1512 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 20  |     657.62 ns |      28.350 ns |     1.554 ns |   3.94 |    0.08 |  0.0172 |    1512 B |          NA |
| For                          | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 20  |     166.76 ns |      70.360 ns |     3.857 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| **ReturnAwaitedTask**            | **ShortRun-.NET 5.0**      | **.NET 5.0**      | **200** | **268,763.48 ns** |  **11,992.296 ns** |   **657.338 ns** | **115.14** |    **0.76** |  **0.4883** |   **57790 B** |          **NA** |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 5.0      | .NET 5.0      | 200 | 321,269.58 ns |  39,770.752 ns | 2,179.969 ns | 137.63 |    1.47 |  0.9766 |   81791 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 5.0      | .NET 5.0      | 200 | 194,886.65 ns |  27,869.529 ns | 1,527.623 ns |  83.49 |    0.81 |  0.2441 |   33792 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 5.0      | .NET 5.0      | 200 | 197,520.68 ns |  13,714.070 ns |   751.714 ns |  84.62 |    0.46 |  0.2441 |   33792 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 5.0      | .NET 5.0      | 200 |   4,482.51 ns |     859.551 ns |    47.115 ns |   1.92 |    0.02 |  0.1678 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 5.0      | .NET 5.0      | 200 |   7,111.50 ns |     312.759 ns |    17.143 ns |   3.05 |    0.02 |  0.1678 |   14472 B |          NA |
| For                          | ShortRun-.NET 5.0      | .NET 5.0      | 200 |   2,334.33 ns |     193.851 ns |    10.626 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET 6.0      | .NET 6.0      | 200 | 168,813.58 ns |  51,156.139 ns | 2,804.041 ns |  65.62 |    1.05 |  0.4883 |   57790 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 6.0      | .NET 6.0      | 200 | 204,983.83 ns | 136,773.741 ns | 7,497.030 ns |  79.68 |    2.76 |  0.9766 |   81790 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 6.0      | .NET 6.0      | 200 | 108,600.44 ns |  29,483.773 ns | 1,616.105 ns |  42.21 |    0.55 |  0.3662 |   33792 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 6.0      | .NET 6.0      | 200 | 108,466.86 ns |  55,094.087 ns | 3,019.893 ns |  42.16 |    1.11 |  0.3662 |   33792 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 6.0      | .NET 6.0      | 200 |   4,415.31 ns |   1,612.896 ns |    88.408 ns |   1.72 |    0.03 |  0.1678 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 6.0      | .NET 6.0      | 200 |   6,987.40 ns |     219.735 ns |    12.044 ns |   2.72 |    0.00 |  0.1678 |   14472 B |          NA |
| For                          | ShortRun-.NET 6.0      | .NET 6.0      | 200 |   2,572.64 ns |      93.227 ns |     5.110 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET 7.0      | .NET 7.0      | 200 | 185,795.70 ns |  33,260.718 ns | 1,823.132 ns |  80.64 |    0.72 |  0.4883 |   57788 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 7.0      | .NET 7.0      | 200 | 229,662.07 ns |  18,115.827 ns |   992.990 ns |  99.68 |    0.41 |  0.9766 |   81791 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 7.0      | .NET 7.0      | 200 | 121,411.73 ns |  16,782.994 ns |   919.933 ns |  52.70 |    0.43 |  0.2441 |   33792 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 7.0      | .NET 7.0      | 200 | 121,628.27 ns |  33,884.452 ns | 1,857.321 ns |  52.79 |    0.87 |  0.2441 |   33792 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 7.0      | .NET 7.0      | 200 |   6,285.01 ns |   2,507.889 ns |   137.466 ns |   2.73 |    0.06 |  0.1678 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 7.0      | .NET 7.0      | 200 |   6,848.00 ns |     314.041 ns |    17.214 ns |   2.97 |    0.01 |  0.1678 |   14472 B |          NA |
| For                          | ShortRun-.NET 7.0      | .NET 7.0      | 200 |   2,303.97 ns |      50.957 ns |     2.793 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET 8.0      | .NET 8.0      | 200 | 156,650.84 ns |  31,979.552 ns | 1,752.907 ns |  97.76 |    0.77 |  0.4883 |   54570 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET 8.0      | .NET 8.0      | 200 | 185,056.45 ns |  26,281.192 ns | 1,440.561 ns | 115.50 |    1.28 |  0.7324 |   75371 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET 8.0      | .NET 8.0      | 200 | 100,447.99 ns |  11,869.074 ns |   650.584 ns |  62.69 |    0.52 |  0.3662 |   33776 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET 8.0      | .NET 8.0      | 200 |  97,073.87 ns |  10,610.180 ns |   581.580 ns |  60.58 |    0.37 |  0.3662 |   33774 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET 8.0      | .NET 8.0      | 200 |   3,572.26 ns |     352.743 ns |    19.335 ns |   2.23 |    0.02 |  0.1717 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET 8.0      | .NET 8.0      | 200 |   5,118.79 ns |     326.951 ns |    17.921 ns |   3.19 |    0.01 |  0.1678 |   14472 B |          NA |
| For                          | ShortRun-.NET 8.0      | .NET 8.0      | 200 |   1,602.33 ns |      98.734 ns |     5.412 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 200 | 306,707.99 ns |  54,775.274 ns | 3,002.418 ns | 130.01 |    5.29 |  8.7891 |     480 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 200 | 394,423.51 ns |  27,019.651 ns | 1,481.038 ns | 167.16 |    5.64 | 12.6953 |     600 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 200 | 231,431.06 ns |  12,601.289 ns |   690.719 ns |  98.09 |    3.51 |  5.1270 |     360 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 200 | 233,260.93 ns |  10,623.562 ns |   582.313 ns |  98.86 |    3.55 |  5.1270 |     360 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 200 |   4,015.89 ns |     584.291 ns |    32.027 ns |   1.70 |    0.04 |  2.2964 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 200 |   7,539.27 ns |     298.951 ns |    16.387 ns |   3.20 |    0.11 |  2.2964 |   14472 B |          NA |
| For                          | ShortRun-.NET Core 2.2 | .NET Core 2.2 | 200 |   2,361.33 ns |   1,471.112 ns |    80.637 ns |   1.00 |    0.00 |       - |         - |          NA |
|                              |                        |               |     |               |                |              |        |         |         |           |             |
| ReturnAwaitedTask            | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 200 | 270,185.20 ns |  18,753.169 ns | 1,027.924 ns | 105.70 |    0.16 |  0.4883 |   57788 B |          NA |
| ReturnDoubleAwaitedTask      | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 200 | 325,189.91 ns |  52,458.007 ns | 2,875.400 ns | 127.21 |    0.57 |  0.9766 |   81790 B |          NA |
| ReturnDoubleTaskWithoutAwait | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 200 | 198,588.06 ns |   9,283.660 ns |   508.869 ns |  77.69 |    0.22 |  0.2441 |   33792 B |          NA |
| ReturnTaskWithoutAwait       | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 200 | 201,344.08 ns |   8,254.310 ns |   452.447 ns |  78.77 |    0.46 |  0.2441 |   33792 B |          NA |
| ReturnTaskFromResult         | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 200 |   4,817.72 ns |   7,668.726 ns |   420.349 ns |   1.88 |    0.17 |  0.1678 |   14472 B |          NA |
| ReturnResultWithAsyncWord    | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 200 |   7,613.96 ns |     467.670 ns |    25.635 ns |   2.98 |    0.01 |  0.1678 |   14472 B |          NA |
| For                          | ShortRun-.NET Core 3.1 | .NET Core 3.1 | 200 |   2,556.29 ns |     249.464 ns |    13.674 ns |   1.00 |    0.00 |       - |         - |          NA |
