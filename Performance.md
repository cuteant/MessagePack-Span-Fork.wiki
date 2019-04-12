# Benchmarks

BenchmarkDotNet=v0.11.3, OS=Windows 10.0.17134.706 (1803/April2018Update/Redstone4)
Intel Xeon CPU E3-1230 V2 3.30GHz, 1 CPU, 8 logical and 4 physical cores
Frequency=3222680 Hz, Resolution=310.3007 ns, Timer=TSC
.NET Core SDK=2.2.105
  [Host]   : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT
  ShortRun : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT

Job=ShortRun  Jit=RyuJit  Platform=X64  
Runtime=Core  IterationCount=1  LaunchCount=1  
WarmupCount=1  

```
|                             Method |           Serializer |         Mean | Error |  DataSize | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|----------------------------------- |--------------------- |-------------:|------:|----------:|------------:|------------:|------------:|--------------------:|
|             AccessTokenDeserialize |            Hyperion_ |  1,221.12 ns |    NA |         - |      0.1507 |           - |           - |               640 B |
|             AccessTokenDeserialize | MessagePack_Official |    325.99 ns |    NA |         - |      0.0529 |           - |           - |               224 B |
|             AccessTokenDeserialize |     MessagePack_Span |    355.04 ns |    NA |         - |      0.0534 |           - |           - |               224 B |
|             AccessTokenDeserialize |          ProtobufNet |  1,679.01 ns |    NA |         - |      0.1411 |           - |           - |               592 B |
|             AccessTokenDeserialize |            SpanJson_ |    569.23 ns |    NA |         - |      0.0582 |           - |           - |               248 B |
|             AccessTokenDeserialize |    Typeless_Official |    436.63 ns |    NA |         - |      0.0534 |           - |           - |               224 B |
|             AccessTokenDeserialize |        Typeless_Span |    462.68 ns |    NA |         - |      0.0529 |           - |           - |               224 B |
|             AccessTokenDeserialize |            Utf8Json_ |    978.19 ns |    NA |         - |      0.0572 |           - |           - |               248 B |
|               AccessTokenSerialize |            Hyperion_ |  1,770.00 ns |    NA |  155.00 B |      0.1755 |           - |           - |               744 B |
|               AccessTokenSerialize | MessagePack_Official |    350.99 ns |    NA |   40.00 B |      0.0148 |           - |           - |                64 B |
|               AccessTokenSerialize |     MessagePack_Span |    352.90 ns |    NA |   40.00 B |      0.0153 |           - |           - |                64 B |
|               AccessTokenSerialize |          ProtobufNet |    831.55 ns |    NA |   33.00 B |      0.1488 |           - |           - |               624 B |
|               AccessTokenSerialize |            SpanJson_ |    426.05 ns |    NA |  126.00 B |      0.0358 |           - |           - |               152 B |
|               AccessTokenSerialize |    Typeless_Official |    373.56 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               AccessTokenSerialize |        Typeless_Span |    371.47 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               AccessTokenSerialize |            Utf8Json_ |    503.82 ns |    NA |  126.00 B |      0.0353 |           - |           - |               152 B |
|            AccountMergeDeserialize |            Hyperion_ |    671.96 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|            AccountMergeDeserialize | MessagePack_Official |    147.62 ns |    NA |         - |      0.0112 |           - |           - |                48 B |
|            AccountMergeDeserialize |     MessagePack_Span |    167.71 ns |    NA |         - |      0.0114 |           - |           - |                48 B |
|            AccountMergeDeserialize |          ProtobufNet |    970.30 ns |    NA |         - |      0.0420 |           - |           - |               176 B |
|            AccountMergeDeserialize |            SpanJson_ |    379.12 ns |    NA |         - |      0.0110 |           - |           - |                48 B |
|            AccountMergeDeserialize |    Typeless_Official |    273.54 ns |    NA |         - |      0.0110 |           - |           - |                48 B |
|            AccountMergeDeserialize |        Typeless_Span |    279.87 ns |    NA |         - |      0.0110 |           - |           - |                48 B |
|            AccountMergeDeserialize |            Utf8Json_ |    623.87 ns |    NA |         - |      0.0114 |           - |           - |                48 B |
|              AccountMergeSerialize |            Hyperion_ |    701.53 ns |    NA |   79.00 B |      0.1364 |           - |           - |               576 B |
|              AccountMergeSerialize | MessagePack_Official |    204.56 ns |    NA |   26.00 B |      0.0134 |           - |           - |                56 B |
|              AccountMergeSerialize |     MessagePack_Span |    211.01 ns |    NA |   26.00 B |      0.0131 |           - |           - |                56 B |
|              AccountMergeSerialize |          ProtobufNet |    739.81 ns |    NA |   18.00 B |      0.1450 |           - |           - |               608 B |
|              AccountMergeSerialize |            SpanJson_ |    306.62 ns |    NA |  105.00 B |      0.0324 |           - |           - |               136 B |
|              AccountMergeSerialize |    Typeless_Official |    328.42 ns |    NA |   78.00 B |      0.0243 |           - |           - |               104 B |
|              AccountMergeSerialize |        Typeless_Span |    266.73 ns |    NA |   78.00 B |      0.0243 |           - |           - |               104 B |
|              AccountMergeSerialize |            Utf8Json_ |    396.57 ns |    NA |  105.00 B |      0.0300 |           - |           - |               128 B |
|                  AnswerDeserialize |            Hyperion_ |  7,718.65 ns |    NA |         - |      0.9918 |           - |           - |              4216 B |
|                  AnswerDeserialize | MessagePack_Official |  3,847.39 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |     MessagePack_Span |  3,758.93 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |          ProtobufNet |  8,318.99 ns |    NA |         - |      1.0071 |           - |           - |              4256 B |
|                  AnswerDeserialize |            SpanJson_ |  6,889.92 ns |    NA |         - |      0.4807 |           - |           - |              2048 B |
|                  AnswerDeserialize |    Typeless_Official |  4,096.76 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |        Typeless_Span |  3,957.58 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |            Utf8Json_ | 11,851.61 ns |    NA |         - |      0.4730 |           - |           - |              2048 B |
|                    AnswerSerialize |            Hyperion_ | 11,049.27 ns |    NA |  954.00 B |      1.0986 |           - |           - |              4632 B |
|                    AnswerSerialize | MessagePack_Official |  3,185.99 ns |    NA |  471.00 B |      0.1144 |           - |           - |               496 B |
|                    AnswerSerialize |     MessagePack_Span |  3,225.77 ns |    NA |  471.00 B |      0.1144 |           - |           - |               496 B |
|                    AnswerSerialize |          ProtobufNet |  3,627.79 ns |    NA |  503.00 B |      0.3166 |           - |           - |              1336 B |
|                    AnswerSerialize |            SpanJson_ |  4,749.04 ns |    NA |   1.83 KB |      0.4501 |           - |           - |              1896 B |
|                    AnswerSerialize |    Typeless_Official |  3,271.33 ns |    NA |  487.00 B |      0.1183 |           - |           - |               512 B |
|                    AnswerSerialize |        Typeless_Span |  3,082.21 ns |    NA |  487.00 B |      0.1183 |           - |           - |               512 B |
|                    AnswerSerialize |            Utf8Json_ |  6,876.74 ns |    NA |   1.83 KB |      0.4501 |           - |           - |              1896 B |
|              BadgeCountDeserialize |            Hyperion_ |    570.14 ns |    NA |         - |      0.0801 |           - |           - |               336 B |
|              BadgeCountDeserialize | MessagePack_Official |    124.80 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |     MessagePack_Span |    133.16 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |          ProtobufNet |    917.82 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              BadgeCountDeserialize |            SpanJson_ |    221.31 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |    Typeless_Official |    224.27 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |        Typeless_Span |    240.72 ns |    NA |         - |      0.0091 |           - |           - |                40 B |
|              BadgeCountDeserialize |            Utf8Json_ |    416.10 ns |    NA |         - |      0.0091 |           - |           - |                40 B |
|                BadgeCountSerialize |            Hyperion_ |    876.74 ns |    NA |   77.00 B |      0.1364 |           - |           - |               576 B |
|                BadgeCountSerialize | MessagePack_Official |    128.73 ns |    NA |   16.00 B |      0.0093 |           - |           - |                40 B |
|                BadgeCountSerialize |     MessagePack_Span |    130.24 ns |    NA |   16.00 B |      0.0093 |           - |           - |                40 B |
|                BadgeCountSerialize |          ProtobufNet |    645.84 ns |    NA |   18.00 B |      0.1450 |           - |           - |               608 B |
|                BadgeCountSerialize |            SpanJson_ |    196.42 ns |    NA |   57.00 B |      0.0207 |           - |           - |                88 B |
|                BadgeCountSerialize |    Typeless_Official |    298.25 ns |    NA |   77.00 B |      0.0243 |           - |           - |               104 B |
|                BadgeCountSerialize |        Typeless_Span |    201.46 ns |    NA |   77.00 B |      0.0246 |           - |           - |               104 B |
|                BadgeCountSerialize |            Utf8Json_ |    214.81 ns |    NA |   57.00 B |      0.0207 |           - |           - |                88 B |
|                   BadgeDeserialize |            Hyperion_ |  2,735.36 ns |    NA |         - |      0.3624 |           - |           - |              1528 B |
|                   BadgeDeserialize | MessagePack_Official |    829.37 ns |    NA |         - |      0.1163 |           - |           - |               488 B |
|                   BadgeDeserialize |     MessagePack_Span |    891.45 ns |    NA |         - |      0.1154 |           - |           - |               488 B |
|                   BadgeDeserialize |          ProtobufNet |  2,686.10 ns |    NA |         - |      0.2556 |           - |           - |              1080 B |
|                   BadgeDeserialize |            SpanJson_ |  1,419.59 ns |    NA |         - |      0.1163 |           - |           - |               488 B |
|                   BadgeDeserialize |    Typeless_Official |  1,033.92 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|                   BadgeDeserialize |        Typeless_Span |  1,094.74 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|                   BadgeDeserialize |            Utf8Json_ |  2,498.26 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|                     BadgeSerialize |            Hyperion_ |  2,926.89 ns |    NA |  439.00 B |      0.4501 |           - |           - |              1904 B |
|                     BadgeSerialize | MessagePack_Official |    709.62 ns |    NA |  100.00 B |      0.0305 |           - |           - |               128 B |
|                     BadgeSerialize |     MessagePack_Span |    752.52 ns |    NA |  100.00 B |      0.0305 |           - |           - |               128 B |
|                     BadgeSerialize |          ProtobufNet |  1,258.97 ns |    NA |  116.00 B |      0.1659 |           - |           - |               704 B |
|                     BadgeSerialize |            SpanJson_ |    965.60 ns |    NA |  393.00 B |      0.0973 |           - |           - |               416 B |
|                     BadgeSerialize |    Typeless_Official |    950.87 ns |    NA |  151.00 B |      0.0401 |           - |           - |               176 B |
|                     BadgeSerialize |        Typeless_Span |    805.39 ns |    NA |  151.00 B |      0.0420 |           - |           - |               176 B |
|                     BadgeSerialize |            Utf8Json_ |  1,215.71 ns |    NA |  393.00 B |      0.0992 |           - |           - |               424 B |
|           ClosedDetailsDeserialize |            Hyperion_ |  3,913.27 ns |    NA |         - |      0.4654 |           - |           - |              1976 B |
|           ClosedDetailsDeserialize | MessagePack_Official |  1,100.64 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |     MessagePack_Span |  1,154.48 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |          ProtobufNet |  3,016.36 ns |    NA |         - |      0.3052 |           - |           - |              1296 B |
|           ClosedDetailsDeserialize |            SpanJson_ |  1,816.06 ns |    NA |         - |      0.1659 |           - |           - |               704 B |
|           ClosedDetailsDeserialize |    Typeless_Official |  1,112.97 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |        Typeless_Span |  1,166.48 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |            Utf8Json_ |  2,728.71 ns |    NA |         - |      0.1678 |           - |           - |               704 B |
|             ClosedDetailsSerialize |            Hyperion_ |  4,262.70 ns |    NA |  658.00 B |      0.7935 |           - |           - |              3352 B |
|             ClosedDetailsSerialize | MessagePack_Official |    863.06 ns |    NA |  107.00 B |      0.0324 |           - |           - |               136 B |
|             ClosedDetailsSerialize |     MessagePack_Span |    837.79 ns |    NA |  107.00 B |      0.0324 |           - |           - |               136 B |
|             ClosedDetailsSerialize |          ProtobufNet |  1,367.86 ns |    NA |  121.00 B |      0.1678 |           - |           - |               712 B |
|             ClosedDetailsSerialize |            SpanJson_ |  1,112.56 ns |    NA |  439.00 B |      0.1087 |           - |           - |               464 B |
|             ClosedDetailsSerialize |    Typeless_Official |    926.91 ns |    NA |  175.00 B |      0.0477 |           - |           - |               200 B |
|             ClosedDetailsSerialize |        Typeless_Span |  1,052.71 ns |    NA |  175.00 B |      0.0458 |           - |           - |               200 B |
|             ClosedDetailsSerialize |            Utf8Json_ |  1,251.67 ns |    NA |  439.00 B |      0.1106 |           - |           - |               472 B |
|                 CommentDeserialize |            Hyperion_ |  3,710.57 ns |    NA |         - |      0.4768 |           - |           - |              2000 B |
|                 CommentDeserialize | MessagePack_Official |  1,410.06 ns |    NA |         - |      0.1869 |           - |           - |               792 B |
|                 CommentDeserialize |     MessagePack_Span |  1,562.84 ns |    NA |         - |      0.1888 |           - |           - |               792 B |
|                 CommentDeserialize |          ProtobufNet |  4,187.88 ns |    NA |         - |      0.4501 |           - |           - |              1912 B |
|                 CommentDeserialize |            SpanJson_ |  2,737.33 ns |    NA |         - |      0.1869 |           - |           - |               792 B |
|                 CommentDeserialize |    Typeless_Official |  1,626.07 ns |    NA |         - |      0.1888 |           - |           - |               792 B |
|                 CommentDeserialize |        Typeless_Span |  1,715.18 ns |    NA |         - |      0.1869 |           - |           - |               792 B |
|                 CommentDeserialize |            Utf8Json_ |  4,937.72 ns |    NA |         - |      0.1831 |           - |           - |               792 B |
|                   CommentSerialize |            Hyperion_ |  4,300.11 ns |    NA |  466.00 B |      0.5035 |           - |           - |              2128 B |
|                   CommentSerialize | MessagePack_Official |  1,849.67 ns |    NA |  181.00 B |      0.0496 |           - |           - |               208 B |
|                   CommentSerialize |     MessagePack_Span |  1,263.59 ns |    NA |  181.00 B |      0.0477 |           - |           - |               208 B |
|                   CommentSerialize |          ProtobufNet |  2,097.74 ns |    NA |  203.00 B |      0.1869 |           - |           - |               792 B |
|                   CommentSerialize |            SpanJson_ |  1,705.41 ns |    NA |  733.00 B |      0.1793 |           - |           - |               760 B |
|                   CommentSerialize |    Typeless_Official |  1,573.36 ns |    NA |  228.00 B |      0.0610 |           - |           - |               256 B |
|                   CommentSerialize |        Typeless_Span |  1,289.37 ns |    NA |  228.00 B |      0.0591 |           - |           - |               256 B |
|                   CommentSerialize |            Utf8Json_ |  2,203.93 ns |    NA |  733.00 B |      0.1793 |           - |           - |               760 B |
|                   ErrorDeserialize |            Hyperion_ |    581.89 ns |    NA |         - |      0.0887 |           - |           - |               376 B |
|                   ErrorDeserialize | MessagePack_Official |    198.16 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|                   ErrorDeserialize |     MessagePack_Span |    226.29 ns |    NA |         - |      0.0322 |           - |           - |               136 B |
|                   ErrorDeserialize |          ProtobufNet |  1,410.91 ns |    NA |         - |      0.1144 |           - |           - |               480 B |
|                   ErrorDeserialize |            SpanJson_ |    306.00 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|                   ErrorDeserialize |    Typeless_Official |    306.57 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|                   ErrorDeserialize |        Typeless_Span |    313.47 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|                   ErrorDeserialize |            Utf8Json_ |    505.26 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|                     ErrorSerialize |            Hyperion_ |    617.56 ns |    NA |   75.00 B |      0.1249 |           - |           - |               528 B |
|                     ErrorSerialize | MessagePack_Official |    190.33 ns |    NA |   24.00 B |      0.0114 |           - |           - |                48 B |
|                     ErrorSerialize |     MessagePack_Span |    218.10 ns |    NA |   24.00 B |      0.0112 |           - |           - |                48 B |
|                     ErrorSerialize |          ProtobufNet |    821.64 ns |    NA |   26.00 B |      0.1469 |           - |           - |               616 B |
|                     ErrorSerialize |            SpanJson_ |    277.02 ns |    NA |   72.00 B |      0.0224 |           - |           - |                96 B |
|                     ErrorSerialize |    Typeless_Official |    425.53 ns |    NA |   75.00 B |      0.0248 |           - |           - |               104 B |
|                     ErrorSerialize |        Typeless_Span |    295.85 ns |    NA |   75.00 B |      0.0243 |           - |           - |               104 B |
|                     ErrorSerialize |            Utf8Json_ |    215.05 ns |    NA |   72.00 B |      0.0226 |           - |           - |                96 B |
|                   EventDeserialize |            Hyperion_ |    997.43 ns |    NA |         - |      0.1316 |           - |           - |               560 B |
|                   EventDeserialize | MessagePack_Official |    311.78 ns |    NA |         - |      0.0377 |           - |           - |               160 B |
|                   EventDeserialize |     MessagePack_Span |    320.84 ns |    NA |         - |      0.0377 |           - |           - |               160 B |
|                   EventDeserialize |          ProtobufNet |  1,641.97 ns |    NA |         - |      0.1202 |           - |           - |               504 B |
|                   EventDeserialize |            SpanJson_ |    586.78 ns |    NA |         - |      0.0372 |           - |           - |               160 B |
|                   EventDeserialize |    Typeless_Official |    452.27 ns |    NA |         - |      0.0377 |           - |           - |               160 B |
|                   EventDeserialize |        Typeless_Span |    420.94 ns |    NA |         - |      0.0381 |           - |           - |               160 B |
|                   EventDeserialize |            Utf8Json_ |  1,015.09 ns |    NA |         - |      0.0362 |           - |           - |               160 B |
|                     EventSerialize |            Hyperion_ |    968.36 ns |    NA |  142.00 B |      0.1621 |           - |           - |               688 B |
|                     EventSerialize | MessagePack_Official |    341.46 ns |    NA |   40.00 B |      0.0148 |           - |           - |                64 B |
|                     EventSerialize |     MessagePack_Span |    335.22 ns |    NA |   40.00 B |      0.0153 |           - |           - |                64 B |
|                     EventSerialize |          ProtobufNet |    927.87 ns |    NA |   36.00 B |      0.1488 |           - |           - |               624 B |
|                     EventSerialize |            SpanJson_ |    438.82 ns |    NA |  141.00 B |      0.0396 |           - |           - |               168 B |
|                     EventSerialize |    Typeless_Official |    448.29 ns |    NA |   85.00 B |      0.0267 |           - |           - |               112 B |
|                     EventSerialize |        Typeless_Span |    417.84 ns |    NA |   85.00 B |      0.0262 |           - |           - |               112 B |
|                     EventSerialize |            Utf8Json_ |    573.78 ns |    NA |  141.00 B |      0.0401 |           - |           - |               168 B |
|              FlagOptionDeserialize |            Hyperion_ |  2,009.92 ns |    NA |         - |      0.2632 |           - |           - |              1120 B |
|              FlagOptionDeserialize | MessagePack_Official |    834.54 ns |    NA |         - |      0.1049 |           - |           - |               440 B |
|              FlagOptionDeserialize |     MessagePack_Span |    775.38 ns |    NA |         - |      0.1049 |           - |           - |               440 B |
|              FlagOptionDeserialize |          ProtobufNet |  2,717.08 ns |    NA |         - |      0.2480 |           - |           - |              1056 B |
|              FlagOptionDeserialize |            SpanJson_ |  1,269.17 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
|              FlagOptionDeserialize |    Typeless_Official |    930.70 ns |    NA |         - |      0.1049 |           - |           - |               440 B |
|              FlagOptionDeserialize |        Typeless_Span |    867.77 ns |    NA |         - |      0.1049 |           - |           - |               440 B |
|              FlagOptionDeserialize |            Utf8Json_ |  2,138.12 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
|                FlagOptionSerialize |            Hyperion_ |  2,843.68 ns |    NA |  231.00 B |      0.2480 |           - |           - |              1056 B |
|                FlagOptionSerialize | MessagePack_Official |    775.04 ns |    NA |   68.00 B |      0.0229 |           - |           - |                96 B |
|                FlagOptionSerialize |     MessagePack_Span |    637.71 ns |    NA |   68.00 B |      0.0219 |           - |           - |                96 B |
|                FlagOptionSerialize |          ProtobufNet |  1,027.38 ns |    NA |   81.00 B |      0.1564 |           - |           - |               664 B |
|                FlagOptionSerialize |            SpanJson_ |    713.92 ns |    NA |  378.00 B |      0.0963 |           - |           - |               408 B |
|                FlagOptionSerialize |    Typeless_Official |    740.31 ns |    NA |  124.00 B |      0.0353 |           - |           - |               152 B |
|                FlagOptionSerialize |        Typeless_Span |    715.76 ns |    NA |  124.00 B |      0.0362 |           - |           - |               152 B |
|                FlagOptionSerialize |            Utf8Json_ |    869.07 ns |    NA |  397.00 B |      0.1001 |           - |           - |               424 B |
|               InboxItemDeserialize |            Hyperion_ |  5,508.91 ns |    NA |         - |      0.7553 |           - |           - |              3184 B |
|               InboxItemDeserialize | MessagePack_Official |  2,246.06 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |     MessagePack_Span |  2,429.22 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |          ProtobufNet |  5,898.07 ns |    NA |         - |      0.9232 |           - |           - |              3880 B |
|               InboxItemDeserialize |            SpanJson_ |  4,097.19 ns |    NA |         - |      0.3967 |           - |           - |              1672 B |
|               InboxItemDeserialize |    Typeless_Official |  2,529.53 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |        Typeless_Span |  2,760.83 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |            Utf8Json_ |  6,614.76 ns |    NA |         - |      0.3967 |           - |           - |              1672 B |
|                 InboxItemSerialize |            Hyperion_ |  6,679.79 ns |    NA |  875.00 B |      0.8850 |           - |           - |              3728 B |
|                 InboxItemSerialize | MessagePack_Official |  1,990.58 ns |    NA |  277.00 B |      0.0687 |           - |           - |               304 B |
|                 InboxItemSerialize |     MessagePack_Span |  2,168.36 ns |    NA |  277.00 B |      0.0687 |           - |           - |               304 B |
|                 InboxItemSerialize |          ProtobufNet |  2,413.39 ns |    NA |  278.00 B |      0.2098 |           - |           - |               888 B |
|                 InboxItemSerialize |            SpanJson_ |  2,748.40 ns |    NA |  939.00 B |      0.2289 |           - |           - |               968 B |
|                 InboxItemSerialize |    Typeless_Official |  2,211.61 ns |    NA |  308.00 B |      0.0763 |           - |           - |               336 B |
|                 InboxItemSerialize |        Typeless_Span |  2,024.06 ns |    NA |  308.00 B |      0.0763 |           - |           - |               336 B |
|                 InboxItemSerialize |            Utf8Json_ |  3,430.04 ns |    NA |  939.00 B |      0.2289 |           - |           - |               968 B |
|                    InfoDeserialize |            Hyperion_ |  5,685.07 ns |    NA |         - |      0.7629 |           - |           - |              3216 B |
|                    InfoDeserialize | MessagePack_Official |  3,465.51 ns |    NA |         - |      0.4158 |           - |           - |              1744 B |
|                    InfoDeserialize |     MessagePack_Span |  2,507.83 ns |    NA |         - |      0.4005 |           - |           - |              1696 B |
|                    InfoDeserialize |          ProtobufNet |  6,502.75 ns |    NA |         - |      0.9155 |           - |           - |              3856 B |
|                    InfoDeserialize |            SpanJson_ |  5,487.35 ns |    NA |         - |      0.3891 |           - |           - |              1648 B |
|                    InfoDeserialize |    Typeless_Official |  3,681.27 ns |    NA |         - |      0.4120 |           - |           - |              1728 B |
|                    InfoDeserialize |        Typeless_Span |  2,755.87 ns |    NA |         - |      0.4005 |           - |           - |              1696 B |
|                    InfoDeserialize |            Utf8Json_ |  8,168.76 ns |    NA |         - |      0.4272 |           - |           - |              1808 B |
|                      InfoSerialize |            Hyperion_ |  6,969.08 ns |    NA |  857.00 B |      0.9384 |           - |           - |              3952 B |
|                      InfoSerialize | MessagePack_Official |  2,756.96 ns |    NA |  313.00 B |      0.1183 |           - |           - |               512 B |
|                      InfoSerialize |     MessagePack_Span |  2,205.56 ns |    NA |  311.00 B |      0.1068 |           - |           - |               456 B |
|                      InfoSerialize |          ProtobufNet |  2,700.40 ns |    NA |  314.00 B |      0.2556 |           - |           - |              1088 B |
|                      InfoSerialize |            SpanJson_ |  3,426.88 ns |    NA |   1.07 KB |      0.2632 |           - |           - |              1120 B |
|                      InfoSerialize |    Typeless_Official |  3,017.83 ns |    NA |  345.00 B |      0.1259 |           - |           - |               544 B |
|                      InfoSerialize |        Typeless_Span |  2,392.92 ns |    NA |  343.00 B |      0.1144 |           - |           - |               488 B |
|                      InfoSerialize |            Utf8Json_ |  4,195.00 ns |    NA |   1.07 KB |      0.3281 |           - |           - |              1408 B |
|           MigrationInfoDeserialize |            Hyperion_ |  4,519.61 ns |    NA |         - |      0.6332 |           - |           - |              2672 B |
|           MigrationInfoDeserialize | MessagePack_Official |  1,896.47 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |     MessagePack_Span |  2,107.44 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |          ProtobufNet |  5,482.89 ns |    NA |         - |      0.8698 |           - |           - |              3680 B |
|           MigrationInfoDeserialize |            SpanJson_ |  3,439.19 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|           MigrationInfoDeserialize |    Typeless_Official |  2,462.91 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |        Typeless_Span |  2,416.42 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |            Utf8Json_ |  5,638.80 ns |    NA |         - |      0.3510 |           - |           - |              1472 B |
|             MigrationInfoSerialize |            Hyperion_ |  5,854.40 ns |    NA |  785.00 B |      0.8316 |           - |           - |              3496 B |
|             MigrationInfoSerialize | MessagePack_Official |  1,890.38 ns |    NA |  238.00 B |      0.0629 |           - |           - |               264 B |
|             MigrationInfoSerialize |     MessagePack_Span |  1,875.70 ns |    NA |  238.00 B |      0.0610 |           - |           - |               264 B |
|             MigrationInfoSerialize |          ProtobufNet |  2,161.52 ns |    NA |  229.00 B |      0.1945 |           - |           - |               816 B |
|             MigrationInfoSerialize |            SpanJson_ |  2,261.54 ns |    NA |  792.00 B |      0.1907 |           - |           - |               816 B |
|             MigrationInfoSerialize |    Typeless_Official |  1,927.77 ns |    NA |  282.00 B |      0.0725 |           - |           - |               312 B |
|             MigrationInfoSerialize |        Typeless_Span |  1,743.99 ns |    NA |  282.00 B |      0.0725 |           - |           - |               312 B |
|             MigrationInfoSerialize |            Utf8Json_ |  2,865.98 ns |    NA |  792.00 B |      0.1945 |           - |           - |               824 B |
|  MobileAssociationBonusDeserialize |            Hyperion_ |    677.82 ns |    NA |         - |      0.0963 |           - |           - |               408 B |
|  MobileAssociationBonusDeserialize | MessagePack_Official |    222.05 ns |    NA |         - |      0.0246 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |     MessagePack_Span |    225.32 ns |    NA |         - |      0.0246 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |          ProtobufNet |  1,460.25 ns |    NA |         - |      0.1068 |           - |           - |               448 B |
|  MobileAssociationBonusDeserialize |            SpanJson_ |    343.50 ns |    NA |         - |      0.0248 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |    Typeless_Official |    311.93 ns |    NA |         - |      0.0243 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |        Typeless_Span |    312.58 ns |    NA |         - |      0.0243 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |            Utf8Json_ |    540.36 ns |    NA |         - |      0.0238 |           - |           - |               104 B |
|    MobileAssociationBonusSerialize |            Hyperion_ |    990.25 ns |    NA |   97.00 B |      0.1411 |           - |           - |               600 B |
|    MobileAssociationBonusSerialize | MessagePack_Official |    266.53 ns |    NA |   29.00 B |      0.0129 |           - |           - |                56 B |
|    MobileAssociationBonusSerialize |     MessagePack_Span |    208.98 ns |    NA |   29.00 B |      0.0131 |           - |           - |                56 B |
|    MobileAssociationBonusSerialize |          ProtobufNet |    805.13 ns |    NA |   31.00 B |      0.1469 |           - |           - |               616 B |
|    MobileAssociationBonusSerialize |            SpanJson_ |    289.49 ns |    NA |   92.00 B |      0.0286 |           - |           - |               120 B |
|    MobileAssociationBonusSerialize |    Typeless_Official |    294.75 ns |    NA |   97.00 B |      0.0300 |           - |           - |               128 B |
|    MobileAssociationBonusSerialize |        Typeless_Span |    365.73 ns |    NA |   97.00 B |      0.0305 |           - |           - |               128 B |
|    MobileAssociationBonusSerialize |            Utf8Json_ |    351.94 ns |    NA |   92.00 B |      0.0281 |           - |           - |               120 B |
|        MobileBadgeAwardDeserialize |            Hyperion_ |  1,686.34 ns |    NA |         - |      0.2232 |           - |           - |               936 B |
|        MobileBadgeAwardDeserialize | MessagePack_Official |    489.94 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |     MessagePack_Span |    525.28 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |          ProtobufNet |  2,037.14 ns |    NA |         - |      0.2098 |           - |           - |               888 B |
|        MobileBadgeAwardDeserialize |            SpanJson_ |    833.93 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |    Typeless_Official |    620.15 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |        Typeless_Span |    624.81 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |            Utf8Json_ |  1,404.88 ns |    NA |         - |      0.0687 |           - |           - |               296 B |
|          MobileBadgeAwardSerialize |            Hyperion_ |  1,734.17 ns |    NA |  274.00 B |      0.3529 |           - |           - |              1480 B |
|          MobileBadgeAwardSerialize | MessagePack_Official |    505.63 ns |    NA |   63.00 B |      0.0200 |           - |           - |                88 B |
|          MobileBadgeAwardSerialize |     MessagePack_Span |    459.39 ns |    NA |   63.00 B |      0.0205 |           - |           - |                88 B |
|          MobileBadgeAwardSerialize |          ProtobufNet |  1,032.98 ns |    NA |   72.00 B |      0.1545 |           - |           - |               656 B |
|          MobileBadgeAwardSerialize |            SpanJson_ |    685.86 ns |    NA |  227.00 B |      0.0601 |           - |           - |               256 B |
|          MobileBadgeAwardSerialize |    Typeless_Official |    552.45 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|          MobileBadgeAwardSerialize |        Typeless_Span |    525.77 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|          MobileBadgeAwardSerialize |            Utf8Json_ |    839.71 ns |    NA |  227.00 B |      0.0591 |           - |           - |               256 B |
|          MobileBannerAdDeserialize |            Hyperion_ |  1,625.08 ns |    NA |         - |      0.2232 |           - |           - |               936 B |
|          MobileBannerAdDeserialize | MessagePack_Official |    379.57 ns |    NA |         - |      0.0629 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |     MessagePack_Span |    413.12 ns |    NA |         - |      0.0625 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |          ProtobufNet |  1,828.30 ns |    NA |         - |      0.1507 |           - |           - |               632 B |
|          MobileBannerAdDeserialize |            SpanJson_ |    616.82 ns |    NA |         - |      0.0687 |           - |           - |               288 B |
|          MobileBannerAdDeserialize |    Typeless_Official |    479.47 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |        Typeless_Span |    511.18 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |            Utf8Json_ |  1,010.64 ns |    NA |         - |      0.0668 |           - |           - |               288 B |
|     MobileBannerAdImageDeserialize |            Hyperion_ |    607.43 ns |    NA |         - |      0.0887 |           - |           - |               376 B |
|     MobileBannerAdImageDeserialize | MessagePack_Official |    159.38 ns |    NA |         - |      0.0207 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |     MessagePack_Span |    183.78 ns |    NA |         - |      0.0210 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |          ProtobufNet |  1,450.65 ns |    NA |         - |      0.1030 |           - |           - |               432 B |
|     MobileBannerAdImageDeserialize |            SpanJson_ |    266.75 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |    Typeless_Official |    261.96 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |        Typeless_Span |    319.64 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |            Utf8Json_ |    418.47 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|       MobileBannerAdImageSerialize |            Hyperion_ |    882.09 ns |    NA |  100.00 B |      0.1364 |           - |           - |               576 B |
|       MobileBannerAdImageSerialize | MessagePack_Official |    165.82 ns |    NA |   20.00 B |      0.0112 |           - |           - |                48 B |
|       MobileBannerAdImageSerialize |     MessagePack_Span |    185.42 ns |    NA |   20.00 B |      0.0114 |           - |           - |                48 B |
|       MobileBannerAdImageSerialize |          ProtobufNet |    763.77 ns |    NA |   22.00 B |      0.1450 |           - |           - |               608 B |
|       MobileBannerAdImageSerialize |            SpanJson_ |    238.22 ns |    NA |   63.00 B |      0.0205 |           - |           - |                88 B |
|       MobileBannerAdImageSerialize |    Typeless_Official |    264.98 ns |    NA |  100.00 B |      0.0300 |           - |           - |               128 B |
|       MobileBannerAdImageSerialize |        Typeless_Span |    259.01 ns |    NA |  100.00 B |      0.0300 |           - |           - |               128 B |
|       MobileBannerAdImageSerialize |            Utf8Json_ |    226.53 ns |    NA |   63.00 B |      0.0207 |           - |           - |                88 B |
|            MobileBannerAdSerialize |            Hyperion_ |  2,049.58 ns |    NA |  306.00 B |      0.3624 |           - |           - |              1528 B |
|            MobileBannerAdSerialize | MessagePack_Official |    378.64 ns |    NA |   45.00 B |      0.0172 |           - |           - |                72 B |
|            MobileBannerAdSerialize |     MessagePack_Span |    354.90 ns |    NA |   45.00 B |      0.0172 |           - |           - |                72 B |
|            MobileBannerAdSerialize |          ProtobufNet |    952.17 ns |    NA |   50.00 B |      0.1526 |           - |           - |               640 B |
|            MobileBannerAdSerialize |            SpanJson_ |    481.10 ns |    NA |  148.00 B |      0.0410 |           - |           - |               176 B |
|            MobileBannerAdSerialize |    Typeless_Official |    557.60 ns |    NA |  105.00 B |      0.0315 |           - |           - |               136 B |
|            MobileBannerAdSerialize |        Typeless_Span |    408.28 ns |    NA |  105.00 B |      0.0319 |           - |           - |               136 B |
|            MobileBannerAdSerialize |            Utf8Json_ |    457.49 ns |    NA |  148.00 B |      0.0415 |           - |           - |               176 B |
|      MobileCareersJobAdDeserialize |            Hyperion_ |  1,010.37 ns |    NA |         - |      0.1335 |           - |           - |               568 B |
|      MobileCareersJobAdDeserialize | MessagePack_Official |    407.27 ns |    NA |         - |      0.0648 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |     MessagePack_Span |    452.61 ns |    NA |         - |      0.0644 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |          ProtobufNet |  1,960.09 ns |    NA |         - |      0.2022 |           - |           - |               864 B |
|      MobileCareersJobAdDeserialize |            SpanJson_ |    610.10 ns |    NA |         - |      0.0648 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |    Typeless_Official |    482.03 ns |    NA |         - |      0.0639 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |        Typeless_Span |    517.93 ns |    NA |         - |      0.0639 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |            Utf8Json_ |    971.22 ns |    NA |         - |      0.0629 |           - |           - |               272 B |
|        MobileCareersJobAdSerialize |            Hyperion_ |  1,227.99 ns |    NA |  120.00 B |      0.1450 |           - |           - |               616 B |
|        MobileCareersJobAdSerialize | MessagePack_Official |    416.49 ns |    NA |   56.00 B |      0.0191 |           - |           - |                80 B |
|        MobileCareersJobAdSerialize |     MessagePack_Span |    399.01 ns |    NA |   56.00 B |      0.0191 |           - |           - |                80 B |
|        MobileCareersJobAdSerialize |          ProtobufNet |    960.98 ns |    NA |   61.00 B |      0.1526 |           - |           - |               648 B |
|        MobileCareersJobAdSerialize |            SpanJson_ |    511.31 ns |    NA |  159.00 B |      0.0429 |           - |           - |               184 B |
|        MobileCareersJobAdSerialize |    Typeless_Official |    562.64 ns |    NA |  120.00 B |      0.0334 |           - |           - |               144 B |
|        MobileCareersJobAdSerialize |        Typeless_Span |    561.16 ns |    NA |  120.00 B |      0.0334 |           - |           - |               144 B |
|        MobileCareersJobAdSerialize |            Utf8Json_ |    439.03 ns |    NA |  159.00 B |      0.0434 |           - |           - |               184 B |
| MobileCommunityBulletinDeserialize |            Hyperion_ |  2,137.50 ns |    NA |         - |      0.2899 |           - |           - |              1224 B |
| MobileCommunityBulletinDeserialize | MessagePack_Official |    724.28 ns |    NA |         - |      0.1097 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |     MessagePack_Span |    742.62 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |          ProtobufNet |  2,426.94 ns |    NA |         - |      0.2556 |           - |           - |              1080 B |
| MobileCommunityBulletinDeserialize |            SpanJson_ |  1,175.04 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
| MobileCommunityBulletinDeserialize |    Typeless_Official |    799.04 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |        Typeless_Span |    892.09 ns |    NA |         - |      0.1097 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |            Utf8Json_ |  2,085.92 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|   MobileCommunityBulletinSerialize |            Hyperion_ |  3,042.61 ns |    NA |  315.00 B |      0.3929 |           - |           - |              1656 B |
|   MobileCommunityBulletinSerialize | MessagePack_Official |    667.37 ns |    NA |   88.00 B |      0.0257 |           - |           - |               112 B |
|   MobileCommunityBulletinSerialize |     MessagePack_Span |    617.95 ns |    NA |   88.00 B |      0.0257 |           - |           - |               112 B |
|   MobileCommunityBulletinSerialize |          ProtobufNet |  1,164.26 ns |    NA |  100.00 B |      0.1640 |           - |           - |               688 B |
|   MobileCommunityBulletinSerialize |            SpanJson_ |    841.18 ns |    NA |  346.00 B |      0.0906 |           - |           - |               384 B |
|   MobileCommunityBulletinSerialize |    Typeless_Official |    847.35 ns |    NA |  157.00 B |      0.0439 |           - |           - |               184 B |
|   MobileCommunityBulletinSerialize |        Typeless_Span |    742.20 ns |    NA |  157.00 B |      0.0439 |           - |           - |               184 B |
|   MobileCommunityBulletinSerialize |            Utf8Json_ |    929.68 ns |    NA |  346.00 B |      0.0887 |           - |           - |               376 B |
|              MobileFeedDeserialize |            Hyperion_ | 19,540.01 ns |    NA |         - |      2.4109 |           - |           - |             10160 B |
|              MobileFeedDeserialize | MessagePack_Official |  8,395.80 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |     MessagePack_Span |  8,629.79 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |          ProtobufNet | 13,536.17 ns |    NA |         - |      2.3499 |           - |           - |              9888 B |
|              MobileFeedDeserialize |            SpanJson_ | 12,405.04 ns |    NA |         - |      1.2207 |           - |           - |              5136 B |
|              MobileFeedDeserialize |    Typeless_Official |  8,664.52 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |        Typeless_Span |  9,351.23 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |            Utf8Json_ | 19,987.38 ns |    NA |         - |      1.2207 |           - |           - |              5136 B |
|                MobileFeedSerialize |            Hyperion_ | 29,412.67 ns |    NA |   2.92 KB |      3.6011 |           - |           - |             15160 B |
|                MobileFeedSerialize | MessagePack_Official |  6,146.07 ns |    NA |  811.00 B |      0.1984 |           - |           - |               840 B |
|                MobileFeedSerialize |     MessagePack_Span |  6,124.47 ns |    NA |  811.00 B |      0.1984 |           - |           - |               840 B |
|                MobileFeedSerialize |          ProtobufNet |  6,045.89 ns |    NA |  916.00 B |      0.5112 |           - |           - |              2168 B |
|                MobileFeedSerialize |            SpanJson_ |  8,999.57 ns |    NA |   3.09 KB |      0.7477 |           - |           - |              3192 B |
|                MobileFeedSerialize |    Typeless_Official |  6,497.86 ns |    NA |  867.00 B |      0.2060 |           - |           - |               896 B |
|                MobileFeedSerialize |        Typeless_Span |  6,281.44 ns |    NA |  867.00 B |      0.2060 |           - |           - |               896 B |
|                MobileFeedSerialize |            Utf8Json_ | 10,206.96 ns |    NA |   3.09 KB |      0.7477 |           - |           - |              3192 B |
|         MobileInboxItemDeserialize |            Hyperion_ |  1,137.45 ns |    NA |         - |      0.1717 |           - |           - |               728 B |
|         MobileInboxItemDeserialize | MessagePack_Official |    549.29 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |     MessagePack_Span |    591.25 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |          ProtobufNet |  2,207.11 ns |    NA |         - |      0.2251 |           - |           - |               952 B |
|         MobileInboxItemDeserialize |            SpanJson_ |    953.38 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |    Typeless_Official |    656.95 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |        Typeless_Span |    674.34 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |            Utf8Json_ |  1,417.66 ns |    NA |         - |      0.0839 |           - |           - |               360 B |
|           MobileInboxItemSerialize |            Hyperion_ |  1,653.28 ns |    NA |  145.00 B |      0.1717 |           - |           - |               720 B |
|           MobileInboxItemSerialize | MessagePack_Official |    551.51 ns |    NA |   84.00 B |      0.0257 |           - |           - |               112 B |
|           MobileInboxItemSerialize |     MessagePack_Span |    526.62 ns |    NA |   84.00 B |      0.0257 |           - |           - |               112 B |
|           MobileInboxItemSerialize |          ProtobufNet |  1,113.42 ns |    NA |   94.00 B |      0.1602 |           - |           - |               680 B |
|           MobileInboxItemSerialize |            SpanJson_ |    692.85 ns |    NA |  258.00 B |      0.0677 |           - |           - |               288 B |
|           MobileInboxItemSerialize |    Typeless_Official |    578.02 ns |    NA |  145.00 B |      0.0410 |           - |           - |               176 B |
|           MobileInboxItemSerialize |        Typeless_Span |    580.41 ns |    NA |  145.00 B |      0.0410 |           - |           - |               176 B |
|           MobileInboxItemSerialize |            Utf8Json_ |    680.24 ns |    NA |  258.00 B |      0.0677 |           - |           - |               288 B |
|         MobilePrivilegeDeserialize |            Hyperion_ |    929.23 ns |    NA |         - |      0.1431 |           - |           - |               600 B |
|         MobilePrivilegeDeserialize | MessagePack_Official |    455.20 ns |    NA |         - |      0.0668 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |     MessagePack_Span |    475.84 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |          ProtobufNet |  2,007.17 ns |    NA |         - |      0.2060 |           - |           - |               872 B |
|         MobilePrivilegeDeserialize |            SpanJson_ |    726.65 ns |    NA |         - |      0.0668 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |    Typeless_Official |    519.49 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |        Typeless_Span |    571.56 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |            Utf8Json_ |  1,166.96 ns |    NA |         - |      0.0668 |           - |           - |               280 B |
|           MobilePrivilegeSerialize |            Hyperion_ |  1,296.85 ns |    NA |  122.00 B |      0.1526 |           - |           - |               648 B |
|           MobilePrivilegeSerialize | MessagePack_Official |    472.63 ns |    NA |   61.00 B |      0.0205 |           - |           - |                88 B |
|           MobilePrivilegeSerialize |     MessagePack_Span |    417.91 ns |    NA |   61.00 B |      0.0205 |           - |           - |                88 B |
|           MobilePrivilegeSerialize |          ProtobufNet |    871.23 ns |    NA |   67.00 B |      0.1554 |           - |           - |               656 B |
|           MobilePrivilegeSerialize |            SpanJson_ |    539.86 ns |    NA |  230.00 B |      0.0601 |           - |           - |               256 B |
|           MobilePrivilegeSerialize |    Typeless_Official |    516.40 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|           MobilePrivilegeSerialize |        Typeless_Span |    478.68 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|           MobilePrivilegeSerialize |            Utf8Json_ |    505.25 ns |    NA |  230.00 B |      0.0601 |           - |           - |               256 B |
|          MobileQuestionDeserialize |            Hyperion_ |  1,606.92 ns |    NA |         - |      0.2155 |           - |           - |               904 B |
|          MobileQuestionDeserialize | MessagePack_Official |    528.93 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|          MobileQuestionDeserialize |     MessagePack_Span |    584.31 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|          MobileQuestionDeserialize |          ProtobufNet |  2,024.21 ns |    NA |         - |      0.1678 |           - |           - |               712 B |
|          MobileQuestionDeserialize |            SpanJson_ |    932.71 ns |    NA |         - |      0.0868 |           - |           - |               368 B |
|          MobileQuestionDeserialize |    Typeless_Official |    660.17 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|          MobileQuestionDeserialize |        Typeless_Span |    655.75 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|          MobileQuestionDeserialize |            Utf8Json_ |  1,606.78 ns |    NA |         - |      0.0858 |           - |           - |               368 B |
|            MobileQuestionSerialize |            Hyperion_ |  2,511.80 ns |    NA |  198.00 B |      0.2174 |           - |           - |               928 B |
|            MobileQuestionSerialize | MessagePack_Official |    557.10 ns |    NA |   73.00 B |      0.0238 |           - |           - |               104 B |
|            MobileQuestionSerialize |     MessagePack_Span |    479.81 ns |    NA |   73.00 B |      0.0238 |           - |           - |               104 B |
|            MobileQuestionSerialize |          ProtobufNet |    896.44 ns |    NA |   81.00 B |      0.1602 |           - |           - |               672 B |
|            MobileQuestionSerialize |            SpanJson_ |    629.25 ns |    NA |  293.00 B |      0.0753 |           - |           - |               320 B |
|            MobileQuestionSerialize |    Typeless_Official |    692.09 ns |    NA |  133.00 B |      0.0372 |           - |           - |               160 B |
|            MobileQuestionSerialize |        Typeless_Span |    599.82 ns |    NA |  133.00 B |      0.0372 |           - |           - |               160 B |
|            MobileQuestionSerialize |            Utf8Json_ |    706.30 ns |    NA |  293.00 B |      0.0753 |           - |           - |               320 B |
|         MobileRepChangeDeserialize |            Hyperion_ |    814.39 ns |    NA |         - |      0.1221 |           - |           - |               512 B |
|         MobileRepChangeDeserialize | MessagePack_Official |    323.00 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |     MessagePack_Span |    368.55 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |          ProtobufNet |  1,726.27 ns |    NA |         - |      0.1335 |           - |           - |               560 B |
|         MobileRepChangeDeserialize |            SpanJson_ |    508.60 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |    Typeless_Official |    420.97 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |        Typeless_Span |    442.06 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |            Utf8Json_ |    803.98 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|           MobileRepChangeSerialize |            Hyperion_ |  1,146.47 ns |    NA |  108.00 B |      0.1431 |           - |           - |               608 B |
|           MobileRepChangeSerialize | MessagePack_Official |    361.65 ns |    NA |   47.00 B |      0.0167 |           - |           - |                72 B |
|           MobileRepChangeSerialize |     MessagePack_Span |    388.42 ns |    NA |   47.00 B |      0.0172 |           - |           - |                72 B |
|           MobileRepChangeSerialize |          ProtobufNet |    920.80 ns |    NA |   51.00 B |      0.1526 |           - |           - |               640 B |
|           MobileRepChangeSerialize |            SpanJson_ |    440.81 ns |    NA |  133.00 B |      0.0377 |           - |           - |               160 B |
|           MobileRepChangeSerialize |    Typeless_Official |    523.45 ns |    NA |  108.00 B |      0.0315 |           - |           - |               136 B |
|           MobileRepChangeSerialize |        Typeless_Span |    394.79 ns |    NA |  108.00 B |      0.0324 |           - |           - |               136 B |
|           MobileRepChangeSerialize |            Utf8Json_ |    400.22 ns |    NA |  133.00 B |      0.0377 |           - |           - |               160 B |
|      MobileUpdateNoticeDeserialize |            Hyperion_ |    589.33 ns |    NA |         - |      0.0906 |           - |           - |               384 B |
|      MobileUpdateNoticeDeserialize | MessagePack_Official |    191.32 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |     MessagePack_Span |    227.17 ns |    NA |         - |      0.0322 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |          ProtobufNet |  1,434.29 ns |    NA |         - |      0.1144 |           - |           - |               480 B |
|      MobileUpdateNoticeDeserialize |            SpanJson_ |    320.35 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |    Typeless_Official |    311.74 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |        Typeless_Span |    312.77 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |            Utf8Json_ |    495.34 ns |    NA |         - |      0.0315 |           - |           - |               136 B |
|        MobileUpdateNoticeSerialize |            Hyperion_ |    771.85 ns |    NA |   85.00 B |      0.1268 |           - |           - |               536 B |
|        MobileUpdateNoticeSerialize | MessagePack_Official |    276.69 ns |    NA |   20.00 B |      0.0110 |           - |           - |                48 B |
|        MobileUpdateNoticeSerialize |     MessagePack_Span |    235.37 ns |    NA |   20.00 B |      0.0110 |           - |           - |                48 B |
|        MobileUpdateNoticeSerialize |          ProtobufNet |    646.55 ns |    NA |   22.00 B |      0.1450 |           - |           - |               608 B |
|        MobileUpdateNoticeSerialize |            SpanJson_ |    248.19 ns |    NA |   83.00 B |      0.0262 |           - |           - |               112 B |
|        MobileUpdateNoticeSerialize |    Typeless_Official |    361.74 ns |    NA |   84.00 B |      0.0262 |           - |           - |               112 B |
|        MobileUpdateNoticeSerialize |        Typeless_Span |    281.74 ns |    NA |   84.00 B |      0.0262 |           - |           - |               112 B |
|        MobileUpdateNoticeSerialize |            Utf8Json_ |    204.70 ns |    NA |   83.00 B |      0.0265 |           - |           - |               112 B |
|             NetworkUserDeserialize |            Hyperion_ |  1,832.06 ns |    NA |         - |      0.2365 |           - |           - |               992 B |
|             NetworkUserDeserialize | MessagePack_Official |    569.62 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|             NetworkUserDeserialize |     MessagePack_Span |    584.37 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|             NetworkUserDeserialize |          ProtobufNet |  2,473.31 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|             NetworkUserDeserialize |            SpanJson_ |  1,307.29 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|             NetworkUserDeserialize |    Typeless_Official |    702.38 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|             NetworkUserDeserialize |        Typeless_Span |    707.90 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|             NetworkUserDeserialize |            Utf8Json_ |  2,163.02 ns |    NA |         - |      0.0572 |           - |           - |               256 B |
|               NetworkUserSerialize |            Hyperion_ |  1,997.91 ns |    NA |  254.00 B |      0.2441 |           - |           - |              1040 B |
|               NetworkUserSerialize | MessagePack_Official |    642.70 ns |    NA |   91.00 B |      0.0277 |           - |           - |               120 B |
|               NetworkUserSerialize |     MessagePack_Span |    609.59 ns |    NA |   91.00 B |      0.0277 |           - |           - |               120 B |
|               NetworkUserSerialize |          ProtobufNet |  1,158.87 ns |    NA |   85.00 B |      0.1602 |           - |           - |               672 B |
|               NetworkUserSerialize |            SpanJson_ |    856.87 ns |    NA |  376.00 B |      0.0944 |           - |           - |               400 B |
|               NetworkUserSerialize |    Typeless_Official |    644.99 ns |    NA |  136.00 B |      0.0391 |           - |           - |               168 B |
|               NetworkUserSerialize |        Typeless_Span |    600.31 ns |    NA |  136.00 B |      0.0391 |           - |           - |               168 B |
|               NetworkUserSerialize |            Utf8Json_ |  1,241.22 ns |    NA |  376.00 B |      0.0954 |           - |           - |               400 B |
|                  NoticeDeserialize |            Hyperion_ |    635.61 ns |    NA |         - |      0.0868 |           - |           - |               368 B |
|                  NoticeDeserialize | MessagePack_Official |    190.21 ns |    NA |         - |      0.0229 |           - |           - |                96 B |
|                  NoticeDeserialize |     MessagePack_Span |    252.05 ns |    NA |         - |      0.0226 |           - |           - |                96 B |
|                  NoticeDeserialize |          ProtobufNet |  1,511.57 ns |    NA |         - |      0.1030 |           - |           - |               440 B |
|                  NoticeDeserialize |            SpanJson_ |    409.36 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|                  NoticeDeserialize |    Typeless_Official |    318.69 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|                  NoticeDeserialize |        Typeless_Span |    321.94 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|                  NoticeDeserialize |            Utf8Json_ |    685.57 ns |    NA |         - |      0.0219 |           - |           - |                96 B |
|                    NoticeSerialize |            Hyperion_ |    727.73 ns |    NA |   86.00 B |      0.1326 |           - |           - |               560 B |
|                    NoticeSerialize | MessagePack_Official |    240.06 ns |    NA |   30.00 B |      0.0129 |           - |           - |                56 B |
|                    NoticeSerialize |     MessagePack_Span |    250.53 ns |    NA |   30.00 B |      0.0129 |           - |           - |                56 B |
|                    NoticeSerialize |          ProtobufNet |    842.65 ns |    NA |   24.00 B |      0.1450 |           - |           - |               608 B |
|                    NoticeSerialize |            SpanJson_ |    339.48 ns |    NA |   98.00 B |      0.0305 |           - |           - |               128 B |
|                    NoticeSerialize |    Typeless_Official |    287.74 ns |    NA |   85.00 B |      0.0262 |           - |           - |               112 B |
|                    NoticeSerialize |        Typeless_Span |    282.87 ns |    NA |   85.00 B |      0.0262 |           - |           - |               112 B |
|                    NoticeSerialize |            Utf8Json_ |    451.30 ns |    NA |   98.00 B |      0.0300 |           - |           - |               128 B |
|            NotificationDeserialize |            Hyperion_ |  5,191.15 ns |    NA |         - |      0.7172 |           - |           - |              3016 B |
|            NotificationDeserialize | MessagePack_Official |  2,074.61 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |     MessagePack_Span |  2,489.89 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |          ProtobufNet |  5,549.65 ns |    NA |         - |      0.8926 |           - |           - |              3752 B |
|            NotificationDeserialize |            SpanJson_ |  3,738.56 ns |    NA |         - |      0.3662 |           - |           - |              1544 B |
|            NotificationDeserialize |    Typeless_Official |  2,226.87 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |        Typeless_Span |  2,407.09 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |            Utf8Json_ |  6,226.98 ns |    NA |         - |      0.3662 |           - |           - |              1544 B |
|              NotificationSerialize |            Hyperion_ |  6,182.30 ns |    NA |  850.00 B |      0.8698 |           - |           - |              3656 B |
|              NotificationSerialize | MessagePack_Official |  2,136.92 ns |    NA |  249.00 B |      0.0648 |           - |           - |               280 B |
|              NotificationSerialize |     MessagePack_Span |  1,948.70 ns |    NA |  249.00 B |      0.0648 |           - |           - |               280 B |
|              NotificationSerialize |          ProtobufNet |  2,262.26 ns |    NA |  246.00 B |      0.1945 |           - |           - |               832 B |
|              NotificationSerialize |            SpanJson_ |  2,653.19 ns |    NA |  876.00 B |      0.2098 |           - |           - |               896 B |
|              NotificationSerialize |    Typeless_Official |  2,092.26 ns |    NA |  283.00 B |      0.0725 |           - |           - |               312 B |
|              NotificationSerialize |        Typeless_Span |  1,871.69 ns |    NA |  283.00 B |      0.0725 |           - |           - |               312 B |
|              NotificationSerialize |            Utf8Json_ |  3,037.68 ns |    NA |  876.00 B |      0.2098 |           - |           - |               888 B |
|        OriginalQuestionDeserialize |            Hyperion_ |    688.77 ns |    NA |         - |      0.0982 |           - |           - |               416 B |
|        OriginalQuestionDeserialize | MessagePack_Official |    191.42 ns |    NA |         - |      0.0229 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |     MessagePack_Span |    217.02 ns |    NA |         - |      0.0226 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |          ProtobufNet |  1,541.93 ns |    NA |         - |      0.1049 |           - |           - |               440 B |
|        OriginalQuestionDeserialize |            SpanJson_ |    336.17 ns |    NA |         - |      0.0229 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |    Typeless_Official |    296.30 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |        Typeless_Span |    307.21 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |            Utf8Json_ |    531.58 ns |    NA |         - |      0.0219 |           - |           - |                96 B |
|          OriginalQuestionSerialize |            Hyperion_ |    989.63 ns |    NA |  110.00 B |      0.1431 |           - |           - |               608 B |
|          OriginalQuestionSerialize | MessagePack_Official |    186.94 ns |    NA |   25.00 B |      0.0134 |           - |           - |                56 B |
|          OriginalQuestionSerialize |     MessagePack_Span |    213.61 ns |    NA |   25.00 B |      0.0131 |           - |           - |                56 B |
|          OriginalQuestionSerialize |          ProtobufNet |    789.61 ns |    NA |   28.00 B |      0.1469 |           - |           - |               616 B |
|          OriginalQuestionSerialize |            SpanJson_ |    280.71 ns |    NA |  103.00 B |      0.0300 |           - |           - |               128 B |
|          OriginalQuestionSerialize |    Typeless_Official |    283.67 ns |    NA |  110.00 B |      0.0319 |           - |           - |               136 B |
|          OriginalQuestionSerialize |        Typeless_Span |    278.10 ns |    NA |  110.00 B |      0.0319 |           - |           - |               136 B |
|          OriginalQuestionSerialize |            Utf8Json_ |    277.30 ns |    NA |  103.00 B |      0.0305 |           - |           - |               128 B |
|                    PostDeserialize |            Hyperion_ |  7,453.09 ns |    NA |         - |      0.9003 |           - |           - |              3784 B |
|                    PostDeserialize | MessagePack_Official |  3,416.02 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |     MessagePack_Span |  3,423.30 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |          ProtobufNet |  7,614.39 ns |    NA |         - |      0.9460 |           - |           - |              4000 B |
|                    PostDeserialize |            SpanJson_ |  5,998.73 ns |    NA |         - |      0.4272 |           - |           - |              1792 B |
|                    PostDeserialize |    Typeless_Official |  3,440.87 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |        Typeless_Span |  3,580.26 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |            Utf8Json_ | 10,652.92 ns |    NA |         - |      0.4272 |           - |           - |              1792 B |
|                      PostSerialize |            Hyperion_ | 10,953.36 ns |    NA |  845.00 B |      1.0223 |           - |           - |              4312 B |
|                      PostSerialize | MessagePack_Official |  3,868.83 ns |    NA |  415.00 B |      0.0992 |           - |           - |               440 B |
|                      PostSerialize |     MessagePack_Span |  2,811.32 ns |    NA |  415.00 B |      0.1030 |           - |           - |               440 B |
|                      PostSerialize |          ProtobufNet |  3,337.01 ns |    NA |  454.00 B |      0.2937 |           - |           - |              1240 B |
|                      PostSerialize |            SpanJson_ |  4,023.49 ns |    NA |   1.64 KB |      0.4044 |           - |           - |              1704 B |
|                      PostSerialize |    Typeless_Official |  3,026.44 ns |    NA |  441.00 B |      0.1068 |           - |           - |               464 B |
|                      PostSerialize |        Typeless_Span |  2,803.90 ns |    NA |  441.00 B |      0.1106 |           - |           - |               472 B |
|                      PostSerialize |            Utf8Json_ |  5,551.79 ns |    NA |   1.64 KB |      0.4044 |           - |           - |              1720 B |
|               PrivilegeDeserialize |            Hyperion_ |    591.86 ns |    NA |         - |      0.0887 |           - |           - |               376 B |
|               PrivilegeDeserialize | MessagePack_Official |    208.76 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|               PrivilegeDeserialize |     MessagePack_Span |    230.59 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|               PrivilegeDeserialize |          ProtobufNet |  1,543.59 ns |    NA |         - |      0.1144 |           - |           - |               480 B |
|               PrivilegeDeserialize |            SpanJson_ |    323.45 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|               PrivilegeDeserialize |    Typeless_Official |    308.08 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|               PrivilegeDeserialize |        Typeless_Span |    315.30 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|               PrivilegeDeserialize |            Utf8Json_ |    482.93 ns |    NA |         - |      0.0315 |           - |           - |               136 B |
|                 PrivilegeSerialize |            Hyperion_ |    774.52 ns |    NA |   79.00 B |      0.1249 |           - |           - |               528 B |
|                 PrivilegeSerialize | MessagePack_Official |    242.38 ns |    NA |   24.00 B |      0.0110 |           - |           - |                48 B |
|                 PrivilegeSerialize |     MessagePack_Span |    219.36 ns |    NA |   24.00 B |      0.0112 |           - |           - |                48 B |
|                 PrivilegeSerialize |          ProtobufNet |    661.72 ns |    NA |   25.00 B |      0.1459 |           - |           - |               616 B |
|                 PrivilegeSerialize |            SpanJson_ |    273.40 ns |    NA |   80.00 B |      0.0243 |           - |           - |               104 B |
|                 PrivilegeSerialize |    Typeless_Official |    278.83 ns |    NA |   79.00 B |      0.0243 |           - |           - |               104 B |
|                 PrivilegeSerialize |        Typeless_Span |    291.81 ns |    NA |   79.00 B |      0.0243 |           - |           - |               104 B |
|                 PrivilegeSerialize |            Utf8Json_ |    221.46 ns |    NA |   80.00 B |      0.0265 |           - |           - |               112 B |
|                QuestionDeserialize |            Hyperion_ | 26,504.70 ns |    NA |         - |      3.3569 |           - |           - |             14160 B |
|                QuestionDeserialize | MessagePack_Official | 14,386.97 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |     MessagePack_Span | 16,799.61 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |          ProtobufNet | 28,535.06 ns |    NA |         - |      3.0518 |           - |           - |             12888 B |
|                QuestionDeserialize |            SpanJson_ | 27,377.64 ns |    NA |         - |      1.9226 |           - |           - |              8136 B |
|                QuestionDeserialize |    Typeless_Official | 15,836.92 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |        Typeless_Span | 16,107.60 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |            Utf8Json_ | 42,689.95 ns |    NA |         - |      1.8921 |           - |           - |              8136 B |
|                  QuestionSerialize |            Hyperion_ | 39,812.40 ns |    NA |   3.15 KB |      3.9063 |           - |           - |             16560 B |
|                  QuestionSerialize | MessagePack_Official | 15,070.76 ns |    NA |   1.61 KB |      0.3967 |           - |           - |              1672 B |
|                  QuestionSerialize |     MessagePack_Span | 12,907.51 ns |    NA |   1.61 KB |      0.3967 |           - |           - |              1672 B |
|                  QuestionSerialize |          ProtobufNet | 11,986.33 ns |    NA |   1.68 KB |      1.4954 |           - |           - |              6336 B |
|                  QuestionSerialize |            SpanJson_ | 18,388.74 ns |    NA |   6.18 KB |      1.4954 |           - |           - |              6352 B |
|                  QuestionSerialize |    Typeless_Official | 11,811.65 ns |    NA |   1.52 KB |      0.3662 |           - |           - |              1584 B |
|                  QuestionSerialize |        Typeless_Span | 11,213.87 ns |    NA |   1.52 KB |      0.3662 |           - |           - |              1584 B |
|                  QuestionSerialize |            Utf8Json_ | 23,439.47 ns |    NA |   6.18 KB |      1.4954 |           - |           - |              6360 B |
|        QuestionTimelineDeserialize |            Hyperion_ |  3,502.69 ns |    NA |         - |      0.4539 |           - |           - |              1912 B |
|        QuestionTimelineDeserialize | MessagePack_Official |  1,314.83 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |     MessagePack_Span |  1,341.32 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |          ProtobufNet |  3,652.89 ns |    NA |         - |      0.3014 |           - |           - |              1272 B |
|        QuestionTimelineDeserialize |            SpanJson_ |  2,735.42 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |    Typeless_Official |  1,388.86 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |        Typeless_Span |  1,502.21 ns |    NA |         - |      0.1621 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |            Utf8Json_ |  4,286.54 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|          QuestionTimelineSerialize |            Hyperion_ |  4,310.73 ns |    NA |  477.00 B |      0.5035 |           - |           - |              2136 B |
|          QuestionTimelineSerialize | MessagePack_Official |  1,621.10 ns |    NA |  171.00 B |      0.0477 |           - |           - |               200 B |
|          QuestionTimelineSerialize |     MessagePack_Span |  1,175.36 ns |    NA |  171.00 B |      0.0458 |           - |           - |               200 B |
|          QuestionTimelineSerialize |          ProtobufNet |  1,707.64 ns |    NA |  193.00 B |      0.1850 |           - |           - |               776 B |
|          QuestionTimelineSerialize |            SpanJson_ |  1,807.19 ns |    NA |  723.00 B |      0.1774 |           - |           - |               752 B |
|          QuestionTimelineSerialize |    Typeless_Official |  1,465.05 ns |    NA |  227.00 B |      0.0591 |           - |           - |               256 B |
|          QuestionTimelineSerialize |        Typeless_Span |  1,159.24 ns |    NA |  227.00 B |      0.0591 |           - |           - |               256 B |
|          QuestionTimelineSerialize |            Utf8Json_ |  2,224.92 ns |    NA |  723.00 B |      0.1793 |           - |           - |               760 B |
|             RelatedSiteDeserialize |            Hyperion_ |  1,014.36 ns |    NA |         - |      0.1354 |           - |           - |               576 B |
|             RelatedSiteDeserialize | MessagePack_Official |    249.47 ns |    NA |         - |      0.0453 |           - |           - |               192 B |
|             RelatedSiteDeserialize |     MessagePack_Span |    324.07 ns |    NA |         - |      0.0458 |           - |           - |               192 B |
|             RelatedSiteDeserialize |          ProtobufNet |  2,500.98 ns |    NA |         - |      0.1278 |           - |           - |               536 B |
|             RelatedSiteDeserialize |            SpanJson_ |    580.21 ns |    NA |         - |      0.0453 |           - |           - |               192 B |
|             RelatedSiteDeserialize |    Typeless_Official |    347.42 ns |    NA |         - |      0.0453 |           - |           - |               192 B |
|             RelatedSiteDeserialize |        Typeless_Span |    388.43 ns |    NA |         - |      0.0458 |           - |           - |               192 B |
|             RelatedSiteDeserialize |            Utf8Json_ |    681.04 ns |    NA |         - |      0.0448 |           - |           - |               192 B |
|               RelatedSiteSerialize |            Hyperion_ |  1,019.31 ns |    NA |  170.00 B |      0.1583 |           - |           - |               672 B |
|               RelatedSiteSerialize | MessagePack_Official |    242.78 ns |    NA |   29.00 B |      0.0129 |           - |           - |                56 B |
|               RelatedSiteSerialize |     MessagePack_Span |    285.82 ns |    NA |   29.00 B |      0.0129 |           - |           - |                56 B |
|               RelatedSiteSerialize |          ProtobufNet |    854.52 ns |    NA |   32.00 B |      0.1469 |           - |           - |               616 B |
|               RelatedSiteSerialize |            SpanJson_ |    355.71 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               RelatedSiteSerialize |    Typeless_Official |    332.63 ns |    NA |   91.00 B |      0.0281 |           - |           - |               120 B |
|               RelatedSiteSerialize |        Typeless_Span |    342.18 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               RelatedSiteSerialize |            Utf8Json_ |    285.93 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|              ReputationDeserialize |            Hyperion_ |  1,482.29 ns |    NA |         - |      0.1869 |           - |           - |               784 B |
|              ReputationDeserialize | MessagePack_Official |    354.53 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|              ReputationDeserialize |     MessagePack_Span |    384.37 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|              ReputationDeserialize |          ProtobufNet |  1,854.77 ns |    NA |         - |      0.1259 |           - |           - |               528 B |
|              ReputationDeserialize |            SpanJson_ |    760.30 ns |    NA |         - |      0.0429 |           - |           - |               184 B |
|              ReputationDeserialize |    Typeless_Official |    469.99 ns |    NA |         - |      0.0429 |           - |           - |               184 B |
|              ReputationDeserialize |        Typeless_Span |    517.35 ns |    NA |         - |      0.0429 |           - |           - |               184 B |
|              ReputationDeserialize |            Utf8Json_ |  1,384.72 ns |    NA |         - |      0.0420 |           - |           - |               184 B |
|       ReputationHistoryDeserialize |            Hyperion_ |    995.23 ns |    NA |         - |      0.1297 |           - |           - |               552 B |
|       ReputationHistoryDeserialize | MessagePack_Official |    196.96 ns |    NA |         - |      0.0153 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |     MessagePack_Span |    224.36 ns |    NA |         - |      0.0150 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |          ProtobufNet |  1,015.78 ns |    NA |         - |      0.0458 |           - |           - |               192 B |
|       ReputationHistoryDeserialize |            SpanJson_ |    546.08 ns |    NA |         - |      0.0143 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |    Typeless_Official |    374.20 ns |    NA |         - |      0.0153 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |        Typeless_Span |    362.50 ns |    NA |         - |      0.0153 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |            Utf8Json_ |    948.99 ns |    NA |         - |      0.0134 |           - |           - |                64 B |
|         ReputationHistorySerialize |            Hyperion_ |  1,038.57 ns |    NA |  176.00 B |      0.1812 |           - |           - |               768 B |
|         ReputationHistorySerialize | MessagePack_Official |    257.16 ns |    NA |   32.00 B |      0.0129 |           - |           - |                56 B |
|         ReputationHistorySerialize |     MessagePack_Span |    250.46 ns |    NA |   32.00 B |      0.0129 |           - |           - |                56 B |
|         ReputationHistorySerialize |          ProtobufNet |    701.83 ns |    NA |   28.00 B |      0.1459 |           - |           - |               616 B |
|         ReputationHistorySerialize |            SpanJson_ |    440.21 ns |    NA |  167.00 B |      0.0472 |           - |           - |               200 B |
|         ReputationHistorySerialize |    Typeless_Official |    387.33 ns |    NA |   89.00 B |      0.0286 |           - |           - |               120 B |
|         ReputationHistorySerialize |        Typeless_Span |    299.71 ns |    NA |   89.00 B |      0.0281 |           - |           - |               120 B |
|         ReputationHistorySerialize |            Utf8Json_ |    600.79 ns |    NA |  167.00 B |      0.0496 |           - |           - |               208 B |
|                ReputationSerialize |            Hyperion_ |  1,462.06 ns |    NA |  212.00 B |      0.2079 |           - |           - |               880 B |
|                ReputationSerialize | MessagePack_Official |    564.43 ns |    NA |   51.00 B |      0.0181 |           - |           - |                80 B |
|                ReputationSerialize |     MessagePack_Span |    401.99 ns |    NA |   51.00 B |      0.0191 |           - |           - |                80 B |
|                ReputationSerialize |          ProtobufNet |    912.36 ns |    NA |   50.00 B |      0.1526 |           - |           - |               640 B |
|                ReputationSerialize |            SpanJson_ |    558.20 ns |    NA |  197.00 B |      0.0544 |           - |           - |               232 B |
|                ReputationSerialize |    Typeless_Official |    447.35 ns |    NA |  101.00 B |      0.0305 |           - |           - |               128 B |
|                ReputationSerialize |        Typeless_Span |    445.00 ns |    NA |  101.00 B |      0.0300 |           - |           - |               128 B |
|                ReputationSerialize |            Utf8Json_ |    810.96 ns |    NA |  197.00 B |      0.0544 |           - |           - |               232 B |
|                RevisionDeserialize |            Hyperion_ |  4,000.80 ns |    NA |         - |      0.5188 |           - |           - |              2192 B |
|                RevisionDeserialize | MessagePack_Official |  1,438.77 ns |    NA |         - |      0.2232 |           - |           - |               944 B |
|                RevisionDeserialize |     MessagePack_Span |  1,486.07 ns |    NA |         - |      0.2251 |           - |           - |               944 B |
|                RevisionDeserialize |          ProtobufNet |  4,096.94 ns |    NA |         - |      0.4959 |           - |           - |              2112 B |
|                RevisionDeserialize |            SpanJson_ |  2,398.17 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|                RevisionDeserialize |    Typeless_Official |  1,667.44 ns |    NA |         - |      0.2251 |           - |           - |               944 B |
|                RevisionDeserialize |        Typeless_Span |  1,757.15 ns |    NA |         - |      0.2251 |           - |           - |               944 B |
|                RevisionDeserialize |            Utf8Json_ |  4,409.50 ns |    NA |         - |      0.2289 |           - |           - |               992 B |
|                  RevisionSerialize |            Hyperion_ |  5,352.55 ns |    NA |  572.00 B |      0.7935 |           - |           - |              3336 B |
|                  RevisionSerialize | MessagePack_Official |  1,594.27 ns |    NA |  166.00 B |      0.0458 |           - |           - |               192 B |
|                  RevisionSerialize |     MessagePack_Span |  1,275.97 ns |    NA |  166.00 B |      0.0439 |           - |           - |               192 B |
|                  RevisionSerialize |          ProtobufNet |  1,751.55 ns |    NA |  181.00 B |      0.1812 |           - |           - |               768 B |
|                  RevisionSerialize |            SpanJson_ |  1,631.96 ns |    NA |  626.00 B |      0.1545 |           - |           - |               656 B |
|                  RevisionSerialize |    Typeless_Official |  1,408.09 ns |    NA |  214.00 B |      0.0553 |           - |           - |               240 B |
|                  RevisionSerialize |        Typeless_Span |  1,298.89 ns |    NA |  214.00 B |      0.0553 |           - |           - |               240 B |
|                  RevisionSerialize |            Utf8Json_ |  2,360.06 ns |    NA |  626.00 B |      0.1564 |           - |           - |               656 B |
|           SearchExcerptDeserialize |            Hyperion_ |  4,500.62 ns |    NA |         - |      0.5798 |           - |           - |              2448 B |
|           SearchExcerptDeserialize | MessagePack_Official |  2,058.42 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|           SearchExcerptDeserialize |     MessagePack_Span |  1,920.18 ns |    NA |         - |      0.2346 |           - |           - |               992 B |
|           SearchExcerptDeserialize |          ProtobufNet |  5,027.67 ns |    NA |         - |      0.5035 |           - |           - |              2136 B |
|           SearchExcerptDeserialize |            SpanJson_ |  3,784.97 ns |    NA |         - |      0.2403 |           - |           - |              1016 B |
|           SearchExcerptDeserialize |    Typeless_Official |  2,168.18 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|           SearchExcerptDeserialize |        Typeless_Span |  2,057.16 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|           SearchExcerptDeserialize |            Utf8Json_ |  6,324.74 ns |    NA |         - |      0.2365 |           - |           - |              1016 B |
|             SearchExcerptSerialize |            Hyperion_ |  6,118.99 ns |    NA |  603.00 B |      0.8392 |           - |           - |              3544 B |
|             SearchExcerptSerialize | MessagePack_Official |  2,273.94 ns |    NA |  259.00 B |      0.0648 |           - |           - |               288 B |
|             SearchExcerptSerialize |     MessagePack_Span |  1,748.05 ns |    NA |  259.00 B |      0.0668 |           - |           - |               288 B |
|             SearchExcerptSerialize |          ProtobufNet |  2,304.05 ns |    NA |  255.00 B |      0.1984 |           - |           - |               840 B |
|             SearchExcerptSerialize |            SpanJson_ |  2,417.23 ns |    NA | 1011.00 B |      0.2441 |           - |           - |              1040 B |
|             SearchExcerptSerialize |    Typeless_Official |  1,749.84 ns |    NA |  288.00 B |      0.0725 |           - |           - |               312 B |
|             SearchExcerptSerialize |        Typeless_Span |  1,667.90 ns |    NA |  288.00 B |      0.0725 |           - |           - |               312 B |
|             SearchExcerptSerialize |            Utf8Json_ |  3,479.77 ns |    NA | 1011.00 B |      0.2441 |           - |           - |              1040 B |
|             ShallowUserDeserialize |            Hyperion_ |  1,641.40 ns |    NA |         - |      0.2155 |           - |           - |               904 B |
|             ShallowUserDeserialize | MessagePack_Official |    463.71 ns |    NA |         - |      0.0625 |           - |           - |               264 B |
|             ShallowUserDeserialize |     MessagePack_Span |    497.59 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |          ProtobufNet |  1,935.88 ns |    NA |         - |      0.1411 |           - |           - |               608 B |
|             ShallowUserDeserialize |            SpanJson_ |    835.65 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |    Typeless_Official |    566.86 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |        Typeless_Span |    615.16 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |            Utf8Json_ |  1,415.61 ns |    NA |         - |      0.0610 |           - |           - |               264 B |
|               ShallowUserSerialize |            Hyperion_ |  1,579.70 ns |    NA |  233.00 B |      0.2193 |           - |           - |               928 B |
|               ShallowUserSerialize | MessagePack_Official |    423.64 ns |    NA |   60.00 B |      0.0210 |           - |           - |                88 B |
|               ShallowUserSerialize |     MessagePack_Span |    443.09 ns |    NA |   60.00 B |      0.0205 |           - |           - |                88 B |
|               ShallowUserSerialize |          ProtobufNet |    960.56 ns |    NA |   70.00 B |      0.1545 |           - |           - |               656 B |
|               ShallowUserSerialize |            SpanJson_ |    591.36 ns |    NA |  239.00 B |      0.0620 |           - |           - |               264 B |
|               ShallowUserSerialize |    Typeless_Official |    669.41 ns |    NA |  117.00 B |      0.0334 |           - |           - |               144 B |
|               ShallowUserSerialize |        Typeless_Span |    645.60 ns |    NA |  117.00 B |      0.0334 |           - |           - |               144 B |
|               ShallowUserSerialize |            Utf8Json_ |    661.32 ns |    NA |  239.00 B |      0.0620 |           - |           - |               264 B |
|                    SiteDeserialize |            Hyperion_ |  4,259.45 ns |    NA |         - |      0.5875 |           - |           - |              2488 B |
|                    SiteDeserialize | MessagePack_Official |  1,823.06 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |     MessagePack_Span |  2,098.89 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |          ProtobufNet |  4,920.37 ns |    NA |         - |      0.8621 |           - |           - |              3632 B |
|                    SiteDeserialize |            SpanJson_ |  3,083.55 ns |    NA |         - |      0.3357 |           - |           - |              1424 B |
|                    SiteDeserialize |    Typeless_Official |  1,920.07 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |        Typeless_Span |  2,107.82 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |            Utf8Json_ |  4,937.53 ns |    NA |         - |      0.3357 |           - |           - |              1424 B |
|                      SiteSerialize |            Hyperion_ |  5,215.74 ns |    NA |  701.00 B |      0.7858 |           - |           - |              3312 B |
|                      SiteSerialize | MessagePack_Official |  1,596.61 ns |    NA |  217.00 B |      0.0591 |           - |           - |               248 B |
|                      SiteSerialize |     MessagePack_Span |  1,713.81 ns |    NA |  217.00 B |      0.0591 |           - |           - |               248 B |
|                      SiteSerialize |          ProtobufNet |  1,977.00 ns |    NA |  215.00 B |      0.1869 |           - |           - |               800 B |
|                      SiteSerialize |            SpanJson_ |  2,206.08 ns |    NA |  706.00 B |      0.1717 |           - |           - |               736 B |
|                      SiteSerialize |    Typeless_Official |  1,700.48 ns |    NA |  254.00 B |      0.0668 |           - |           - |               280 B |
|                      SiteSerialize |        Typeless_Span |  1,622.18 ns |    NA |  254.00 B |      0.0668 |           - |           - |               280 B |
|                      SiteSerialize |            Utf8Json_ |  2,397.71 ns |    NA |  706.00 B |      0.1755 |           - |           - |               744 B |
|                 StylingDeserialize |            Hyperion_ |    586.87 ns |    NA |         - |      0.0963 |           - |           - |               408 B |
|                 StylingDeserialize | MessagePack_Official |    247.36 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|                 StylingDeserialize |     MessagePack_Span |    278.87 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|                 StylingDeserialize |          ProtobufNet |  1,611.19 ns |    NA |         - |      0.1259 |           - |           - |               528 B |
|                 StylingDeserialize |            SpanJson_ |    380.19 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|                 StylingDeserialize |    Typeless_Official |    342.23 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|                 StylingDeserialize |        Typeless_Span |    363.70 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|                 StylingDeserialize |            Utf8Json_ |    551.66 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|                   StylingSerialize |            Hyperion_ |    508.78 ns |    NA |   91.00 B |      0.1230 |           - |           - |               520 B |
|                   StylingSerialize | MessagePack_Official |    297.30 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|                   StylingSerialize |     MessagePack_Span |    264.01 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|                   StylingSerialize |          ProtobufNet |    699.00 ns |    NA |   30.00 B |      0.1459 |           - |           - |               616 B |
|                   StylingSerialize |            SpanJson_ |    307.60 ns |    NA |   93.00 B |      0.0286 |           - |           - |               120 B |
|                   StylingSerialize |    Typeless_Official |    302.77 ns |    NA |   91.00 B |      0.0281 |           - |           - |               120 B |
|                   StylingSerialize |        Typeless_Span |    327.53 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|                   StylingSerialize |            Utf8Json_ |    213.29 ns |    NA |   93.00 B |      0.0284 |           - |           - |               120 B |
|           SuggestedEditDeserialize |            Hyperion_ |  3,316.37 ns |    NA |         - |      0.4234 |           - |           - |              1784 B |
|           SuggestedEditDeserialize | MessagePack_Official |  1,096.72 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |     MessagePack_Span |  1,149.41 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |          ProtobufNet |  3,460.19 ns |    NA |         - |      0.3014 |           - |           - |              1272 B |
|           SuggestedEditDeserialize |            SpanJson_ |  2,194.33 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|           SuggestedEditDeserialize |    Typeless_Official |  1,317.60 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |        Typeless_Span |  1,377.22 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |            Utf8Json_ |  3,825.84 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|             SuggestedEditSerialize |            Hyperion_ |  4,080.79 ns |    NA |  489.00 B |      0.4883 |           - |           - |              2072 B |
|             SuggestedEditSerialize | MessagePack_Official |  1,071.48 ns |    NA |  155.00 B |      0.0420 |           - |           - |               184 B |
|             SuggestedEditSerialize |     MessagePack_Span |  1,086.46 ns |    NA |  155.00 B |      0.0420 |           - |           - |               184 B |
|             SuggestedEditSerialize |          ProtobufNet |  1,599.02 ns |    NA |  151.00 B |      0.1736 |           - |           - |               736 B |
|             SuggestedEditSerialize |            SpanJson_ |  1,440.24 ns |    NA |  572.00 B |      0.1411 |           - |           - |               592 B |
|             SuggestedEditSerialize |    Typeless_Official |  1,330.45 ns |    NA |  196.00 B |      0.0515 |           - |           - |               224 B |
|             SuggestedEditSerialize |        Typeless_Span |  1,098.69 ns |    NA |  196.00 B |      0.0515 |           - |           - |               224 B |
|             SuggestedEditSerialize |            Utf8Json_ |  2,122.78 ns |    NA |  572.00 B |      0.1373 |           - |           - |               592 B |
|                     TagDeserialize |            Hyperion_ |  1,416.51 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                     TagDeserialize | MessagePack_Official |    414.20 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|                     TagDeserialize |     MessagePack_Span |    480.57 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|                     TagDeserialize |          ProtobufNet |  1,680.27 ns |    NA |         - |      0.1488 |           - |           - |               624 B |
|                     TagDeserialize |            SpanJson_ |    759.98 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|                     TagDeserialize |    Typeless_Official |    603.01 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|                     TagDeserialize |        Typeless_Span |    547.99 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|                     TagDeserialize |            Utf8Json_ |  1,389.90 ns |    NA |         - |      0.0668 |           - |           - |               280 B |
|                TagScoreDeserialize |            Hyperion_ |  1,976.38 ns |    NA |         - |      0.2518 |           - |           - |              1064 B |
|                TagScoreDeserialize | MessagePack_Official |    560.15 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |     MessagePack_Span |    591.32 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |          ProtobufNet |  2,128.38 ns |    NA |         - |      0.1526 |           - |           - |               648 B |
|                TagScoreDeserialize |            SpanJson_ |  1,015.40 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |    Typeless_Official |    660.62 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |        Typeless_Span |    663.12 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |            Utf8Json_ |  1,710.46 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                  TagScoreSerialize |            Hyperion_ |  2,233.10 ns |    NA |  298.00 B |      0.3853 |           - |           - |              1624 B |
|                  TagScoreSerialize | MessagePack_Official |    496.16 ns |    NA |   71.00 B |      0.0219 |           - |           - |                96 B |
|                  TagScoreSerialize |     MessagePack_Span |    511.31 ns |    NA |   71.00 B |      0.0219 |           - |           - |                96 B |
|                  TagScoreSerialize |          ProtobufNet |  1,062.15 ns |    NA |   83.00 B |      0.1602 |           - |           - |               672 B |
|                  TagScoreSerialize |            SpanJson_ |    688.88 ns |    NA |  293.00 B |      0.0753 |           - |           - |               320 B |
|                  TagScoreSerialize |    Typeless_Official |    736.09 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|                  TagScoreSerialize |        Typeless_Span |    632.10 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|                  TagScoreSerialize |            Utf8Json_ |    929.50 ns |    NA |  293.00 B |      0.0753 |           - |           - |               320 B |
|                       TagSerialize |            Hyperion_ |  2,062.75 ns |    NA |  158.00 B |      0.1984 |           - |           - |               840 B |
|                       TagSerialize | MessagePack_Official |    552.62 ns |    NA |   48.00 B |      0.0162 |           - |           - |                72 B |
|                       TagSerialize |     MessagePack_Span |    469.42 ns |    NA |   48.00 B |      0.0167 |           - |           - |                72 B |
|                       TagSerialize |          ProtobufNet |    967.99 ns |    NA |   46.00 B |      0.1507 |           - |           - |               632 B |
|                       TagSerialize |            SpanJson_ |    496.21 ns |    NA |  204.00 B |      0.0544 |           - |           - |               232 B |
|                       TagSerialize |    Typeless_Official |    581.64 ns |    NA |   91.00 B |      0.0277 |           - |           - |               120 B |
|                       TagSerialize |        Typeless_Span |    509.21 ns |    NA |   91.00 B |      0.0277 |           - |           - |               120 B |
|                       TagSerialize |            Utf8Json_ |    732.43 ns |    NA |  204.00 B |      0.0544 |           - |           - |               232 B |
|              TagSynonymDeserialize |            Hyperion_ |    759.80 ns |    NA |         - |      0.1087 |           - |           - |               456 B |
|              TagSynonymDeserialize | MessagePack_Official |    315.24 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |     MessagePack_Span |    324.94 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |          ProtobufNet |  1,878.87 ns |    NA |         - |      0.1221 |           - |           - |               512 B |
|              TagSynonymDeserialize |            SpanJson_ |    708.96 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |    Typeless_Official |    535.47 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |        Typeless_Span |    454.81 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |            Utf8Json_ |  1,186.45 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|                TagSynonymSerialize |            Hyperion_ |    855.13 ns |    NA |  100.00 B |      0.1421 |           - |           - |               600 B |
|                TagSynonymSerialize | MessagePack_Official |    384.03 ns |    NA |   54.00 B |      0.0191 |           - |           - |                80 B |
|                TagSynonymSerialize |     MessagePack_Span |    400.45 ns |    NA |   54.00 B |      0.0191 |           - |           - |                80 B |
|                TagSynonymSerialize |          ProtobufNet |    839.75 ns |    NA |   42.00 B |      0.1507 |           - |           - |               632 B |
|                TagSynonymSerialize |            SpanJson_ |    534.86 ns |    NA |  177.00 B |      0.0486 |           - |           - |               208 B |
|                TagSynonymSerialize |    Typeless_Official |    507.65 ns |    NA |   98.00 B |      0.0296 |           - |           - |               128 B |
|                TagSynonymSerialize |        Typeless_Span |    392.92 ns |    NA |   98.00 B |      0.0305 |           - |           - |               128 B |
|                TagSynonymSerialize |            Utf8Json_ |    689.04 ns |    NA |  177.00 B |      0.0486 |           - |           - |               208 B |
|                 TagWikiDeserialize |            Hyperion_ |  3,010.14 ns |    NA |         - |      0.4005 |           - |           - |              1688 B |
|                 TagWikiDeserialize | MessagePack_Official |  1,304.23 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                 TagWikiDeserialize |     MessagePack_Span |  1,406.83 ns |    NA |         - |      0.1812 |           - |           - |               760 B |
|                 TagWikiDeserialize |          ProtobufNet |  4,735.20 ns |    NA |         - |      0.4425 |           - |           - |              1880 B |
|                 TagWikiDeserialize |            SpanJson_ |  2,505.76 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                 TagWikiDeserialize |    Typeless_Official |  1,441.02 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                 TagWikiDeserialize |        Typeless_Span |  1,555.13 ns |    NA |         - |      0.1812 |           - |           - |               760 B |
|                 TagWikiDeserialize |            Utf8Json_ |  4,189.35 ns |    NA |         - |      0.1755 |           - |           - |               760 B |
|                   TagWikiSerialize |            Hyperion_ |  3,513.68 ns |    NA |  401.00 B |      0.4501 |           - |           - |              1896 B |
|                   TagWikiSerialize | MessagePack_Official |  1,670.96 ns |    NA |  178.00 B |      0.0496 |           - |           - |               208 B |
|                   TagWikiSerialize |     MessagePack_Span |  1,261.73 ns |    NA |  178.00 B |      0.0477 |           - |           - |               208 B |
|                   TagWikiSerialize |          ProtobufNet |  1,795.33 ns |    NA |  190.00 B |      0.1850 |           - |           - |               776 B |
|                   TagWikiSerialize |            SpanJson_ |  1,620.12 ns |    NA |  703.00 B |      0.1717 |           - |           - |               728 B |
|                   TagWikiSerialize |    Typeless_Official |  1,448.32 ns |    NA |  219.00 B |      0.0572 |           - |           - |               248 B |
|                   TagWikiSerialize |        Typeless_Span |  1,454.11 ns |    NA |  219.00 B |      0.0591 |           - |           - |               248 B |
|                   TagWikiSerialize |            Utf8Json_ |  2,044.83 ns |    NA |  703.00 B |      0.1717 |           - |           - |               728 B |
|                  TopTagDeserialize |            Hyperion_ |    760.86 ns |    NA |         - |      0.1068 |           - |           - |               448 B |
|                  TopTagDeserialize | MessagePack_Official |    250.39 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |     MessagePack_Span |    269.77 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |          ProtobufNet |  1,434.92 ns |    NA |         - |      0.1087 |           - |           - |               456 B |
|                  TopTagDeserialize |            SpanJson_ |    453.00 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |    Typeless_Official |    358.91 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |        Typeless_Span |    368.26 ns |    NA |         - |      0.0267 |           - |           - |               112 B |
|                  TopTagDeserialize |            Utf8Json_ |    735.20 ns |    NA |         - |      0.0257 |           - |           - |               112 B |
|                    TopTagSerialize |            Hyperion_ |  1,125.31 ns |    NA |   87.00 B |      0.1488 |           - |           - |               632 B |
|                    TopTagSerialize | MessagePack_Official |    290.83 ns |    NA |   35.00 B |      0.0148 |           - |           - |                64 B |
|                    TopTagSerialize |     MessagePack_Span |    245.15 ns |    NA |   35.00 B |      0.0148 |           - |           - |                64 B |
|                    TopTagSerialize |          ProtobufNet |    783.97 ns |    NA |   39.00 B |      0.1488 |           - |           - |               624 B |
|                    TopTagSerialize |            SpanJson_ |    352.21 ns |    NA |  150.00 B |      0.0415 |           - |           - |               176 B |
|                    TopTagSerialize |    Typeless_Official |    321.30 ns |    NA |   87.00 B |      0.0262 |           - |           - |               112 B |
|                    TopTagSerialize |        Typeless_Span |    372.34 ns |    NA |   87.00 B |      0.0267 |           - |           - |               112 B |
|                    TopTagSerialize |            Utf8Json_ |    417.72 ns |    NA |  150.00 B |      0.0415 |           - |           - |               176 B |
|                    UserDeserialize |            Hyperion_ |  2,841.46 ns |    NA |         - |      0.3891 |           - |           - |              1640 B |
|                    UserDeserialize | MessagePack_Official |  1,255.62 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|                    UserDeserialize |     MessagePack_Span |  1,455.42 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|                    UserDeserialize |          ProtobufNet |  3,867.97 ns |    NA |         - |      0.2823 |           - |           - |              1192 B |
|                    UserDeserialize |            SpanJson_ |  3,130.27 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|                    UserDeserialize |    Typeless_Official |  1,507.92 ns |    NA |         - |      0.1431 |           - |           - |               600 B |
|                    UserDeserialize |        Typeless_Span |  1,461.94 ns |    NA |         - |      0.1431 |           - |           - |               600 B |
|                    UserDeserialize |            Utf8Json_ |  4,777.72 ns |    NA |         - |      0.1373 |           - |           - |               600 B |
|                      UserSerialize |            Hyperion_ |  3,898.58 ns |    NA |  355.00 B |      0.4730 |           - |           - |              1992 B |
|                      UserSerialize | MessagePack_Official |  1,551.76 ns |    NA |  210.00 B |      0.0572 |           - |           - |               240 B |
|                      UserSerialize |     MessagePack_Span |  1,281.41 ns |    NA |  210.00 B |      0.0553 |           - |           - |               240 B |
|                      UserSerialize |          ProtobufNet |  1,752.46 ns |    NA |  215.00 B |      0.1907 |           - |           - |               800 B |
|                      UserSerialize |            SpanJson_ |  2,047.00 ns |    NA |  897.00 B |      0.2174 |           - |           - |               928 B |
|                      UserSerialize |    Typeless_Official |  1,492.28 ns |    NA |  236.00 B |      0.0610 |           - |           - |               264 B |
|                      UserSerialize |        Typeless_Span |  1,246.46 ns |    NA |  236.00 B |      0.0610 |           - |           - |               264 B |
|                      UserSerialize |            Utf8Json_ |  2,861.51 ns |    NA |  897.00 B |      0.2174 |           - |           - |               928 B |
|            UserTimelineDeserialize |            Hyperion_ |  1,610.20 ns |    NA |         - |      0.2193 |           - |           - |               920 B |
|            UserTimelineDeserialize | MessagePack_Official |    484.22 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |     MessagePack_Span |    500.40 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |          ProtobufNet |  2,092.54 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|            UserTimelineDeserialize |            SpanJson_ |  1,013.27 ns |    NA |         - |      0.0591 |           - |           - |               256 B |
|            UserTimelineDeserialize |    Typeless_Official |    631.30 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |        Typeless_Span |    616.62 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |            Utf8Json_ |  1,791.12 ns |    NA |         - |      0.0591 |           - |           - |               256 B |
|              UserTimelineSerialize |            Hyperion_ |  2,117.57 ns |    NA |  241.00 B |      0.2251 |           - |           - |               960 B |
|              UserTimelineSerialize | MessagePack_Official |    554.29 ns |    NA |   70.00 B |      0.0219 |           - |           - |                96 B |
|              UserTimelineSerialize |     MessagePack_Span |    512.19 ns |    NA |   70.00 B |      0.0219 |           - |           - |                96 B |
|              UserTimelineSerialize |          ProtobufNet |    924.16 ns |    NA |   72.00 B |      0.1554 |           - |           - |               656 B |
|              UserTimelineSerialize |            SpanJson_ |    702.43 ns |    NA |  274.00 B |      0.0715 |           - |           - |               304 B |
|              UserTimelineSerialize |    Typeless_Official |    719.42 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|              UserTimelineSerialize |        Typeless_Span |    551.89 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|              UserTimelineSerialize |            Utf8Json_ |    961.52 ns |    NA |  274.00 B |      0.0706 |           - |           - |               304 B |
|         WritePermissionDeserialize |            Hyperion_ |    805.60 ns |    NA |         - |      0.1163 |           - |           - |               488 B |
|         WritePermissionDeserialize | MessagePack_Official |    264.20 ns |    NA |         - |      0.0281 |           - |           - |               120 B |
|         WritePermissionDeserialize |     MessagePack_Span |    275.39 ns |    NA |         - |      0.0281 |           - |           - |               120 B |
|         WritePermissionDeserialize |          ProtobufNet |  1,352.81 ns |    NA |         - |      0.1087 |           - |           - |               464 B |
|         WritePermissionDeserialize |            SpanJson_ |    498.14 ns |    NA |         - |      0.0277 |           - |           - |               120 B |
|         WritePermissionDeserialize |    Typeless_Official |    414.34 ns |    NA |         - |      0.0286 |           - |           - |               120 B |
|         WritePermissionDeserialize |        Typeless_Span |    361.93 ns |    NA |         - |      0.0286 |           - |           - |               120 B |
|         WritePermissionDeserialize |            Utf8Json_ |    817.75 ns |    NA |         - |      0.0277 |           - |           - |               120 B |
|           WritePermissionSerialize |            Hyperion_ |  1,027.18 ns |    NA |   92.00 B |      0.1564 |           - |           - |               664 B |
|           WritePermissionSerialize | MessagePack_Official |    251.98 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|           WritePermissionSerialize |     MessagePack_Span |    256.23 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|           WritePermissionSerialize |          ProtobufNet |    697.59 ns |    NA |   34.00 B |      0.1488 |           - |           - |               624 B |
|           WritePermissionSerialize |            SpanJson_ |    314.73 ns |    NA |  168.00 B |      0.0453 |           - |           - |               192 B |
|           WritePermissionSerialize |    Typeless_Official |    342.84 ns |    NA |   89.00 B |      0.0281 |           - |           - |               120 B |
|           WritePermissionSerialize |        Typeless_Span |    328.95 ns |    NA |   89.00 B |      0.0286 |           - |           - |               120 B |
|           WritePermissionSerialize |            Utf8Json_ |    385.08 ns |    NA |  168.00 B |      0.0472 |           - |           - |               200 B |
