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
|             AccessTokenDeserialize |            Hyperion_ |  1,277.60 ns |    NA |         - |      0.1507 |           - |           - |               640 B |
|             AccessTokenDeserialize | MessagePack_Official |    317.24 ns |    NA |         - |      0.0529 |           - |           - |               224 B |
|             AccessTokenDeserialize |     MessagePack_Span |    351.68 ns |    NA |         - |      0.0534 |           - |           - |               224 B |
|             AccessTokenDeserialize |          ProtobufNet |  1,842.75 ns |    NA |         - |      0.1411 |           - |           - |               592 B |
|             AccessTokenDeserialize |            SpanJson_ |    599.80 ns |    NA |         - |      0.0591 |           - |           - |               248 B |
|             AccessTokenDeserialize |    Typeless_Official |    472.86 ns |    NA |         - |      0.0529 |           - |           - |               224 B |
|             AccessTokenDeserialize |        Typeless_Span |    466.75 ns |    NA |         - |      0.0529 |           - |           - |               224 B |
|             AccessTokenDeserialize |            Utf8Json_ |  1,146.86 ns |    NA |         - |      0.0591 |           - |           - |               248 B |
|               AccessTokenSerialize |            Hyperion_ |  1,787.11 ns |    NA |  155.00 B |      0.1755 |           - |           - |               744 B |
|               AccessTokenSerialize | MessagePack_Official |    328.58 ns |    NA |   40.00 B |      0.0148 |           - |           - |                64 B |
|               AccessTokenSerialize |     MessagePack_Span |    345.48 ns |    NA |   40.00 B |      0.0153 |           - |           - |                64 B |
|               AccessTokenSerialize |          ProtobufNet |    951.49 ns |    NA |   33.00 B |      0.1488 |           - |           - |               624 B |
|               AccessTokenSerialize |            SpanJson_ |    443.82 ns |    NA |  125.00 B |      0.0358 |           - |           - |               152 B |
|               AccessTokenSerialize |    Typeless_Official |    381.72 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               AccessTokenSerialize |        Typeless_Span |    380.97 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               AccessTokenSerialize |            Utf8Json_ |    517.88 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|            AccountMergeDeserialize |            Hyperion_ |    627.38 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|            AccountMergeDeserialize | MessagePack_Official |    154.29 ns |    NA |         - |      0.0112 |           - |           - |                48 B |
|            AccountMergeDeserialize |     MessagePack_Span |    172.88 ns |    NA |         - |      0.0114 |           - |           - |                48 B |
|            AccountMergeDeserialize |          ProtobufNet |  1,015.92 ns |    NA |         - |      0.0420 |           - |           - |               176 B |
|            AccountMergeDeserialize |            SpanJson_ |    393.34 ns |    NA |         - |      0.0110 |           - |           - |                48 B |
|            AccountMergeDeserialize |    Typeless_Official |    277.21 ns |    NA |         - |      0.0110 |           - |           - |                48 B |
|            AccountMergeDeserialize |        Typeless_Span |    287.33 ns |    NA |         - |      0.0110 |           - |           - |                48 B |
|            AccountMergeDeserialize |            Utf8Json_ |    640.64 ns |    NA |         - |      0.0114 |           - |           - |                48 B |
|              AccountMergeSerialize |            Hyperion_ |    876.33 ns |    NA |   79.00 B |      0.1364 |           - |           - |               576 B |
|              AccountMergeSerialize | MessagePack_Official |    215.70 ns |    NA |   26.00 B |      0.0131 |           - |           - |                56 B |
|              AccountMergeSerialize |     MessagePack_Span |    199.51 ns |    NA |   26.00 B |      0.0131 |           - |           - |                56 B |
|              AccountMergeSerialize |          ProtobufNet |    739.40 ns |    NA |   19.00 B |      0.1450 |           - |           - |               608 B |
|              AccountMergeSerialize |            SpanJson_ |    332.02 ns |    NA |  105.00 B |      0.0324 |           - |           - |               136 B |
|              AccountMergeSerialize |    Typeless_Official |    330.10 ns |    NA |   78.00 B |      0.0243 |           - |           - |               104 B |
|              AccountMergeSerialize |        Typeless_Span |    236.64 ns |    NA |   78.00 B |      0.0246 |           - |           - |               104 B |
|              AccountMergeSerialize |            Utf8Json_ |    417.38 ns |    NA |  105.00 B |      0.0319 |           - |           - |               136 B |
|                  AnswerDeserialize |            Hyperion_ |  8,018.69 ns |    NA |         - |      0.9918 |           - |           - |              4216 B |
|                  AnswerDeserialize | MessagePack_Official |  3,937.72 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |     MessagePack_Span |  4,039.23 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |          ProtobufNet |  8,635.70 ns |    NA |         - |      1.0071 |           - |           - |              4256 B |
|                  AnswerDeserialize |            SpanJson_ |  7,259.85 ns |    NA |         - |      0.4807 |           - |           - |              2048 B |
|                  AnswerDeserialize |    Typeless_Official |  4,240.39 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |        Typeless_Span |  4,167.87 ns |    NA |         - |      0.4730 |           - |           - |              2000 B |
|                  AnswerDeserialize |            Utf8Json_ | 12,767.17 ns |    NA |         - |      0.4730 |           - |           - |              2048 B |
|                    AnswerSerialize |            Hyperion_ | 11,454.63 ns |    NA |  954.00 B |      1.0986 |           - |           - |              4632 B |
|                    AnswerSerialize | MessagePack_Official |  4,549.13 ns |    NA |  469.00 B |      0.1144 |           - |           - |               496 B |
|                    AnswerSerialize |     MessagePack_Span |  3,414.45 ns |    NA |  469.00 B |      0.1144 |           - |           - |               496 B |
|                    AnswerSerialize |          ProtobufNet |  3,767.72 ns |    NA |  497.00 B |      0.3166 |           - |           - |              1336 B |
|                    AnswerSerialize |            SpanJson_ |  4,809.54 ns |    NA |   1.82 KB |      0.4501 |           - |           - |              1896 B |
|                    AnswerSerialize |    Typeless_Official |  3,209.43 ns |    NA |  485.00 B |      0.1183 |           - |           - |               512 B |
|                    AnswerSerialize |        Typeless_Span |  3,218.91 ns |    NA |  485.00 B |      0.1183 |           - |           - |               512 B |
|                    AnswerSerialize |            Utf8Json_ |  6,572.95 ns |    NA |   1.82 KB |      0.4501 |           - |           - |              1904 B |
|              BadgeCountDeserialize |            Hyperion_ |    581.71 ns |    NA |         - |      0.0801 |           - |           - |               336 B |
|              BadgeCountDeserialize | MessagePack_Official |    131.08 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |     MessagePack_Span |    137.10 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |          ProtobufNet |    847.29 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              BadgeCountDeserialize |            SpanJson_ |    219.61 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |    Typeless_Official |    232.93 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |        Typeless_Span |    225.45 ns |    NA |         - |      0.0093 |           - |           - |                40 B |
|              BadgeCountDeserialize |            Utf8Json_ |    355.30 ns |    NA |         - |      0.0091 |           - |           - |                40 B |
|                BadgeCountSerialize |            Hyperion_ |    676.12 ns |    NA |   77.00 B |      0.1364 |           - |           - |               576 B |
|                BadgeCountSerialize | MessagePack_Official |    138.54 ns |    NA |   16.00 B |      0.0093 |           - |           - |                40 B |
|                BadgeCountSerialize |     MessagePack_Span |    131.62 ns |    NA |   16.00 B |      0.0093 |           - |           - |                40 B |
|                BadgeCountSerialize |          ProtobufNet |    683.68 ns |    NA |   18.00 B |      0.1450 |           - |           - |               608 B |
|                BadgeCountSerialize |            SpanJson_ |    214.86 ns |    NA |   56.00 B |      0.0207 |           - |           - |                88 B |
|                BadgeCountSerialize |    Typeless_Official |    302.01 ns |    NA |   77.00 B |      0.0243 |           - |           - |               104 B |
|                BadgeCountSerialize |        Typeless_Span |    208.84 ns |    NA |   77.00 B |      0.0246 |           - |           - |               104 B |
|                BadgeCountSerialize |            Utf8Json_ |    224.49 ns |    NA |   56.00 B |      0.0188 |           - |           - |                80 B |
|                   BadgeDeserialize |            Hyperion_ |  2,799.58 ns |    NA |         - |      0.3624 |           - |           - |              1528 B |
|                   BadgeDeserialize | MessagePack_Official |    833.74 ns |    NA |         - |      0.1163 |           - |           - |               488 B |
|                   BadgeDeserialize |     MessagePack_Span |    951.42 ns |    NA |         - |      0.1154 |           - |           - |               488 B |
|                   BadgeDeserialize |          ProtobufNet |  2,813.45 ns |    NA |         - |      0.2556 |           - |           - |              1080 B |
|                   BadgeDeserialize |            SpanJson_ |  1,477.06 ns |    NA |         - |      0.1163 |           - |           - |               488 B |
|                   BadgeDeserialize |    Typeless_Official |  1,027.20 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|                   BadgeDeserialize |        Typeless_Span |  1,015.16 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|                   BadgeDeserialize |            Utf8Json_ |  2,578.77 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|                     BadgeSerialize |            Hyperion_ |  2,923.05 ns |    NA |  439.00 B |      0.4501 |           - |           - |              1904 B |
|                     BadgeSerialize | MessagePack_Official |    768.77 ns |    NA |  100.00 B |      0.0305 |           - |           - |               128 B |
|                     BadgeSerialize |     MessagePack_Span |    760.59 ns |    NA |  100.00 B |      0.0305 |           - |           - |               128 B |
|                     BadgeSerialize |          ProtobufNet |  1,301.71 ns |    NA |  117.00 B |      0.1659 |           - |           - |               704 B |
|                     BadgeSerialize |            SpanJson_ |  1,021.70 ns |    NA |  395.00 B |      0.0992 |           - |           - |               424 B |
|                     BadgeSerialize |    Typeless_Official |  1,017.59 ns |    NA |  151.00 B |      0.0401 |           - |           - |               176 B |
|                     BadgeSerialize |        Typeless_Span |    829.56 ns |    NA |  151.00 B |      0.0410 |           - |           - |               176 B |
|                     BadgeSerialize |            Utf8Json_ |  1,206.85 ns |    NA |  395.00 B |      0.0992 |           - |           - |               424 B |
|           ClosedDetailsDeserialize |            Hyperion_ |  3,767.87 ns |    NA |         - |      0.4692 |           - |           - |              1976 B |
|           ClosedDetailsDeserialize | MessagePack_Official |  1,129.59 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |     MessagePack_Span |  1,130.09 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |          ProtobufNet |  3,141.75 ns |    NA |         - |      0.3090 |           - |           - |              1296 B |
|           ClosedDetailsDeserialize |            SpanJson_ |  1,742.69 ns |    NA |         - |      0.1659 |           - |           - |               704 B |
|           ClosedDetailsDeserialize |    Typeless_Official |  1,155.07 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |        Typeless_Span |  1,196.92 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           ClosedDetailsDeserialize |            Utf8Json_ |  2,797.52 ns |    NA |         - |      0.1640 |           - |           - |               704 B |
|             ClosedDetailsSerialize |            Hyperion_ |  4,427.46 ns |    NA |  658.00 B |      0.7935 |           - |           - |              3352 B |
|             ClosedDetailsSerialize | MessagePack_Official |    926.73 ns |    NA |  107.00 B |      0.0324 |           - |           - |               136 B |
|             ClosedDetailsSerialize |     MessagePack_Span |    879.59 ns |    NA |  107.00 B |      0.0315 |           - |           - |               136 B |
|             ClosedDetailsSerialize |          ProtobufNet |  1,532.38 ns |    NA |  124.00 B |      0.1678 |           - |           - |               712 B |
|             ClosedDetailsSerialize |            SpanJson_ |  1,130.99 ns |    NA |  443.00 B |      0.1106 |           - |           - |               472 B |
|             ClosedDetailsSerialize |    Typeless_Official |  1,081.66 ns |    NA |  175.00 B |      0.0458 |           - |           - |               200 B |
|             ClosedDetailsSerialize |        Typeless_Span |  1,029.81 ns |    NA |  175.00 B |      0.0458 |           - |           - |               200 B |
|             ClosedDetailsSerialize |            Utf8Json_ |  1,223.01 ns |    NA |  443.00 B |      0.1106 |           - |           - |               472 B |
|                 CommentDeserialize |            Hyperion_ |  3,698.87 ns |    NA |         - |      0.4768 |           - |           - |              2000 B |
|                 CommentDeserialize | MessagePack_Official |  1,440.84 ns |    NA |         - |      0.1869 |           - |           - |               792 B |
|                 CommentDeserialize |     MessagePack_Span |  1,615.94 ns |    NA |         - |      0.1888 |           - |           - |               792 B |
|                 CommentDeserialize |          ProtobufNet |  4,427.97 ns |    NA |         - |      0.4501 |           - |           - |              1912 B |
|                 CommentDeserialize |            SpanJson_ |  2,712.54 ns |    NA |         - |      0.1869 |           - |           - |               792 B |
|                 CommentDeserialize |    Typeless_Official |  1,725.10 ns |    NA |         - |      0.1888 |           - |           - |               792 B |
|                 CommentDeserialize |        Typeless_Span |  1,616.42 ns |    NA |         - |      0.1888 |           - |           - |               792 B |
|                 CommentDeserialize |            Utf8Json_ |  4,783.65 ns |    NA |         - |      0.1831 |           - |           - |               792 B |
|                   CommentSerialize |            Hyperion_ |  4,604.49 ns |    NA |  466.00 B |      0.5035 |           - |           - |              2128 B |
|                   CommentSerialize | MessagePack_Official |  1,348.59 ns |    NA |  181.00 B |      0.0477 |           - |           - |               208 B |
|                   CommentSerialize |     MessagePack_Span |  1,373.56 ns |    NA |  181.00 B |      0.0477 |           - |           - |               208 B |
|                   CommentSerialize |          ProtobufNet |  1,920.44 ns |    NA |  203.00 B |      0.1869 |           - |           - |               792 B |
|                   CommentSerialize |            SpanJson_ |  1,731.01 ns |    NA |  739.00 B |      0.1812 |           - |           - |               768 B |
|                   CommentSerialize |    Typeless_Official |  1,474.47 ns |    NA |  228.00 B |      0.0591 |           - |           - |               256 B |
|                   CommentSerialize |        Typeless_Span |  1,349.06 ns |    NA |  228.00 B |      0.0610 |           - |           - |               256 B |
|                   CommentSerialize |            Utf8Json_ |  2,406.79 ns |    NA |  739.00 B |      0.1793 |           - |           - |               760 B |
|                   ErrorDeserialize |            Hyperion_ |    611.38 ns |    NA |         - |      0.0887 |           - |           - |               376 B |
|                   ErrorDeserialize | MessagePack_Official |    207.50 ns |    NA |         - |      0.0322 |           - |           - |               136 B |
|                   ErrorDeserialize |     MessagePack_Span |    241.69 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|                   ErrorDeserialize |          ProtobufNet |  1,519.64 ns |    NA |         - |      0.1144 |           - |           - |               480 B |
|                   ErrorDeserialize |            SpanJson_ |    315.68 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|                   ErrorDeserialize |    Typeless_Official |    307.97 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|                   ErrorDeserialize |        Typeless_Span |    453.44 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|                   ErrorDeserialize |            Utf8Json_ |    478.06 ns |    NA |         - |      0.0315 |           - |           - |               136 B |
|                     ErrorSerialize |            Hyperion_ |    825.16 ns |    NA |   75.00 B |      0.1249 |           - |           - |               528 B |
|                     ErrorSerialize | MessagePack_Official |    196.03 ns |    NA |   24.00 B |      0.0114 |           - |           - |                48 B |
|                     ErrorSerialize |     MessagePack_Span |    216.31 ns |    NA |   24.00 B |      0.0112 |           - |           - |                48 B |
|                     ErrorSerialize |          ProtobufNet |    842.39 ns |    NA |   26.00 B |      0.1469 |           - |           - |               616 B |
|                     ErrorSerialize |            SpanJson_ |    281.54 ns |    NA |   72.00 B |      0.0229 |           - |           - |                96 B |
|                     ErrorSerialize |    Typeless_Official |    441.94 ns |    NA |   75.00 B |      0.0248 |           - |           - |               104 B |
|                     ErrorSerialize |        Typeless_Span |    301.66 ns |    NA |   75.00 B |      0.0243 |           - |           - |               104 B |
|                     ErrorSerialize |            Utf8Json_ |    217.92 ns |    NA |   72.00 B |      0.0226 |           - |           - |                96 B |
|                   EventDeserialize |            Hyperion_ |  1,040.17 ns |    NA |         - |      0.1316 |           - |           - |               560 B |
|                   EventDeserialize | MessagePack_Official |    288.81 ns |    NA |         - |      0.0377 |           - |           - |               160 B |
|                   EventDeserialize |     MessagePack_Span |    318.12 ns |    NA |         - |      0.0381 |           - |           - |               160 B |
|                   EventDeserialize |          ProtobufNet |  1,773.68 ns |    NA |         - |      0.1202 |           - |           - |               504 B |
|                   EventDeserialize |            SpanJson_ |    610.03 ns |    NA |         - |      0.0381 |           - |           - |               160 B |
|                   EventDeserialize |    Typeless_Official |    467.08 ns |    NA |         - |      0.0372 |           - |           - |               160 B |
|                   EventDeserialize |        Typeless_Span |    423.03 ns |    NA |         - |      0.0381 |           - |           - |               160 B |
|                   EventDeserialize |            Utf8Json_ |  1,022.95 ns |    NA |         - |      0.0381 |           - |           - |               160 B |
|                     EventSerialize |            Hyperion_ |  1,074.35 ns |    NA |  142.00 B |      0.1621 |           - |           - |               688 B |
|                     EventSerialize | MessagePack_Official |    414.45 ns |    NA |   40.00 B |      0.0153 |           - |           - |                64 B |
|                     EventSerialize |     MessagePack_Span |    347.94 ns |    NA |   40.00 B |      0.0153 |           - |           - |                64 B |
|                     EventSerialize |          ProtobufNet |    820.34 ns |    NA |   36.00 B |      0.1488 |           - |           - |               624 B |
|                     EventSerialize |            SpanJson_ |    456.04 ns |    NA |  143.00 B |      0.0396 |           - |           - |               168 B |
|                     EventSerialize |    Typeless_Official |    528.24 ns |    NA |   85.00 B |      0.0257 |           - |           - |               112 B |
|                     EventSerialize |        Typeless_Span |    368.36 ns |    NA |   85.00 B |      0.0267 |           - |           - |               112 B |
|                     EventSerialize |            Utf8Json_ |    577.78 ns |    NA |  143.00 B |      0.0401 |           - |           - |               168 B |
|              FlagOptionDeserialize |            Hyperion_ |  1,978.22 ns |    NA |         - |      0.2632 |           - |           - |              1120 B |
|              FlagOptionDeserialize | MessagePack_Official |    935.79 ns |    NA |         - |      0.1040 |           - |           - |               440 B |
|              FlagOptionDeserialize |     MessagePack_Span |    848.03 ns |    NA |         - |      0.1040 |           - |           - |               440 B |
|              FlagOptionDeserialize |          ProtobufNet |  2,828.42 ns |    NA |         - |      0.2480 |           - |           - |              1056 B |
|              FlagOptionDeserialize |            SpanJson_ |  1,241.84 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
|              FlagOptionDeserialize |    Typeless_Official |    989.18 ns |    NA |         - |      0.1030 |           - |           - |               440 B |
|              FlagOptionDeserialize |        Typeless_Span |    903.93 ns |    NA |         - |      0.1040 |           - |           - |               440 B |
|              FlagOptionDeserialize |            Utf8Json_ |  2,255.10 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
|                FlagOptionSerialize |            Hyperion_ |  2,869.48 ns |    NA |  231.00 B |      0.2480 |           - |           - |              1056 B |
|                FlagOptionSerialize | MessagePack_Official |    789.52 ns |    NA |   68.00 B |      0.0229 |           - |           - |                96 B |
|                FlagOptionSerialize |     MessagePack_Span |    671.52 ns |    NA |   68.00 B |      0.0229 |           - |           - |                96 B |
|                FlagOptionSerialize |          ProtobufNet |  1,205.55 ns |    NA |   82.00 B |      0.1602 |           - |           - |               672 B |
|                FlagOptionSerialize |            SpanJson_ |    719.82 ns |    NA |  377.00 B |      0.0963 |           - |           - |               408 B |
|                FlagOptionSerialize |    Typeless_Official |    776.67 ns |    NA |  124.00 B |      0.0362 |           - |           - |               152 B |
|                FlagOptionSerialize |        Typeless_Span |    737.23 ns |    NA |  124.00 B |      0.0362 |           - |           - |               152 B |
|                FlagOptionSerialize |            Utf8Json_ |    854.93 ns |    NA |  396.00 B |      0.1001 |           - |           - |               424 B |
|               InboxItemDeserialize |            Hyperion_ |  5,429.43 ns |    NA |         - |      0.7553 |           - |           - |              3184 B |
|               InboxItemDeserialize | MessagePack_Official |  2,299.49 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |     MessagePack_Span |  2,577.33 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |          ProtobufNet |  6,157.09 ns |    NA |         - |      0.9232 |           - |           - |              3880 B |
|               InboxItemDeserialize |            SpanJson_ |  4,232.48 ns |    NA |         - |      0.3967 |           - |           - |              1672 B |
|               InboxItemDeserialize |    Typeless_Official |  2,504.72 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |        Typeless_Span |  2,691.68 ns |    NA |         - |      0.3777 |           - |           - |              1600 B |
|               InboxItemDeserialize |            Utf8Json_ |  6,745.72 ns |    NA |         - |      0.3967 |           - |           - |              1672 B |
|                 InboxItemSerialize |            Hyperion_ |  6,851.60 ns |    NA |  875.00 B |      0.8850 |           - |           - |              3728 B |
|                 InboxItemSerialize | MessagePack_Official |  2,058.61 ns |    NA |  277.00 B |      0.0687 |           - |           - |               304 B |
|                 InboxItemSerialize |     MessagePack_Span |  2,224.39 ns |    NA |  277.00 B |      0.0687 |           - |           - |               304 B |
|                 InboxItemSerialize |          ProtobufNet |  2,596.26 ns |    NA |  278.00 B |      0.2098 |           - |           - |               888 B |
|                 InboxItemSerialize |            SpanJson_ |  2,745.95 ns |    NA |  938.00 B |      0.2289 |           - |           - |               968 B |
|                 InboxItemSerialize |    Typeless_Official |  2,247.39 ns |    NA |  308.00 B |      0.0763 |           - |           - |               336 B |
|                 InboxItemSerialize |        Typeless_Span |  2,137.69 ns |    NA |  308.00 B |      0.0763 |           - |           - |               336 B |
|                 InboxItemSerialize |            Utf8Json_ |  3,527.10 ns |    NA |  938.00 B |      0.2289 |           - |           - |               968 B |
|                    InfoDeserialize |            Hyperion_ |  5,529.18 ns |    NA |         - |      0.7629 |           - |           - |              3216 B |
|                    InfoDeserialize | MessagePack_Official |  3,525.37 ns |    NA |         - |      0.4158 |           - |           - |              1744 B |
|                    InfoDeserialize |     MessagePack_Span |  3,565.93 ns |    NA |         - |      0.4120 |           - |           - |              1736 B |
|                    InfoDeserialize |          ProtobufNet |  6,424.95 ns |    NA |         - |      0.9155 |           - |           - |              3856 B |
|                    InfoDeserialize |            SpanJson_ |  5,728.18 ns |    NA |         - |      0.3891 |           - |           - |              1648 B |
|                    InfoDeserialize |    Typeless_Official |  3,850.66 ns |    NA |         - |      0.4120 |           - |           - |              1744 B |
|                    InfoDeserialize |        Typeless_Span |  4,012.35 ns |    NA |         - |      0.4120 |           - |           - |              1736 B |
|                    InfoDeserialize |            Utf8Json_ |  8,390.92 ns |    NA |         - |      0.4272 |           - |           - |              1816 B |
|                      InfoSerialize |            Hyperion_ |  7,289.98 ns |    NA |  857.00 B |      0.9384 |           - |           - |              3952 B |
|                      InfoSerialize | MessagePack_Official |  2,663.57 ns |    NA |  312.00 B |      0.1183 |           - |           - |               504 B |
|                      InfoSerialize |     MessagePack_Span |  2,773.07 ns |    NA |  312.00 B |      0.1183 |           - |           - |               504 B |
|                      InfoSerialize |          ProtobufNet |  2,782.47 ns |    NA |  314.00 B |      0.2518 |           - |           - |              1072 B |
|                      InfoSerialize |            SpanJson_ |  3,572.48 ns |    NA |   1.07 KB |      0.2632 |           - |           - |              1120 B |
|                      InfoSerialize |    Typeless_Official |  3,033.02 ns |    NA |  344.00 B |      0.1259 |           - |           - |               544 B |
|                      InfoSerialize |        Typeless_Span |  2,830.21 ns |    NA |  344.00 B |      0.1297 |           - |           - |               544 B |
|                      InfoSerialize |            Utf8Json_ |  4,338.29 ns |    NA |   1.07 KB |      0.3281 |           - |           - |              1408 B |
|           MigrationInfoDeserialize |            Hyperion_ |  4,656.70 ns |    NA |         - |      0.6332 |           - |           - |              2672 B |
|           MigrationInfoDeserialize | MessagePack_Official |  1,937.21 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |     MessagePack_Span |  2,178.28 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |          ProtobufNet |  5,756.06 ns |    NA |         - |      0.8698 |           - |           - |              3680 B |
|           MigrationInfoDeserialize |            SpanJson_ |  3,564.43 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|           MigrationInfoDeserialize |    Typeless_Official |  2,164.02 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |        Typeless_Span |  2,361.62 ns |    NA |         - |      0.3319 |           - |           - |              1400 B |
|           MigrationInfoDeserialize |            Utf8Json_ |  5,787.33 ns |    NA |         - |      0.3433 |           - |           - |              1472 B |
|             MigrationInfoSerialize |            Hyperion_ |  5,974.25 ns |    NA |  785.00 B |      0.8316 |           - |           - |              3496 B |
|             MigrationInfoSerialize | MessagePack_Official |  1,794.65 ns |    NA |  238.00 B |      0.0629 |           - |           - |               264 B |
|             MigrationInfoSerialize |     MessagePack_Span |  1,948.30 ns |    NA |  238.00 B |      0.0610 |           - |           - |               264 B |
|             MigrationInfoSerialize |          ProtobufNet |  2,248.12 ns |    NA |  230.00 B |      0.1945 |           - |           - |               816 B |
|             MigrationInfoSerialize |            SpanJson_ |  2,351.51 ns |    NA |  798.00 B |      0.1945 |           - |           - |               824 B |
|             MigrationInfoSerialize |    Typeless_Official |  1,894.94 ns |    NA |  282.00 B |      0.0725 |           - |           - |               312 B |
|             MigrationInfoSerialize |        Typeless_Span |  1,885.59 ns |    NA |  282.00 B |      0.0725 |           - |           - |               312 B |
|             MigrationInfoSerialize |            Utf8Json_ |  2,852.42 ns |    NA |  798.00 B |      0.1945 |           - |           - |               824 B |
|  MobileAssociationBonusDeserialize |            Hyperion_ |    722.86 ns |    NA |         - |      0.0963 |           - |           - |               408 B |
|  MobileAssociationBonusDeserialize | MessagePack_Official |    207.03 ns |    NA |         - |      0.0246 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |     MessagePack_Span |    227.19 ns |    NA |         - |      0.0246 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |          ProtobufNet |  1,515.63 ns |    NA |         - |      0.1068 |           - |           - |               448 B |
|  MobileAssociationBonusDeserialize |            SpanJson_ |    355.57 ns |    NA |         - |      0.0243 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |    Typeless_Official |    317.72 ns |    NA |         - |      0.0243 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |        Typeless_Span |    309.48 ns |    NA |         - |      0.0243 |           - |           - |               104 B |
|  MobileAssociationBonusDeserialize |            Utf8Json_ |    537.01 ns |    NA |         - |      0.0248 |           - |           - |               104 B |
|    MobileAssociationBonusSerialize |            Hyperion_ |    902.65 ns |    NA |   97.00 B |      0.1421 |           - |           - |               600 B |
|    MobileAssociationBonusSerialize | MessagePack_Official |    276.61 ns |    NA |   29.00 B |      0.0129 |           - |           - |                56 B |
|    MobileAssociationBonusSerialize |     MessagePack_Span |    201.28 ns |    NA |   29.00 B |      0.0131 |           - |           - |                56 B |
|    MobileAssociationBonusSerialize |          ProtobufNet |    680.68 ns |    NA |   32.00 B |      0.1459 |           - |           - |               616 B |
|    MobileAssociationBonusSerialize |            SpanJson_ |    300.41 ns |    NA |   93.00 B |      0.0286 |           - |           - |               120 B |
|    MobileAssociationBonusSerialize |    Typeless_Official |    434.27 ns |    NA |   97.00 B |      0.0305 |           - |           - |               128 B |
|    MobileAssociationBonusSerialize |        Typeless_Span |    368.20 ns |    NA |   97.00 B |      0.0305 |           - |           - |               128 B |
|    MobileAssociationBonusSerialize |            Utf8Json_ |    302.46 ns |    NA |   93.00 B |      0.0286 |           - |           - |               120 B |
|        MobileBadgeAwardDeserialize |            Hyperion_ |  1,772.80 ns |    NA |         - |      0.2232 |           - |           - |               936 B |
|        MobileBadgeAwardDeserialize | MessagePack_Official |    512.73 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |     MessagePack_Span |    535.14 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |          ProtobufNet |  2,125.52 ns |    NA |         - |      0.2098 |           - |           - |               888 B |
|        MobileBadgeAwardDeserialize |            SpanJson_ |    882.68 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |    Typeless_Official |    620.76 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |        Typeless_Span |    630.13 ns |    NA |         - |      0.0696 |           - |           - |               296 B |
|        MobileBadgeAwardDeserialize |            Utf8Json_ |  1,448.17 ns |    NA |         - |      0.0687 |           - |           - |               296 B |
|          MobileBadgeAwardSerialize |            Hyperion_ |  1,867.40 ns |    NA |  274.00 B |      0.3510 |           - |           - |              1480 B |
|          MobileBadgeAwardSerialize | MessagePack_Official |    516.54 ns |    NA |   63.00 B |      0.0200 |           - |           - |                88 B |
|          MobileBadgeAwardSerialize |     MessagePack_Span |    462.90 ns |    NA |   63.00 B |      0.0205 |           - |           - |                88 B |
|          MobileBadgeAwardSerialize |          ProtobufNet |    909.49 ns |    NA |   72.00 B |      0.1554 |           - |           - |               656 B |
|          MobileBadgeAwardSerialize |            SpanJson_ |    623.12 ns |    NA |  228.00 B |      0.0601 |           - |           - |               256 B |
|          MobileBadgeAwardSerialize |    Typeless_Official |    689.61 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|          MobileBadgeAwardSerialize |        Typeless_Span |    585.19 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|          MobileBadgeAwardSerialize |            Utf8Json_ |    713.27 ns |    NA |  228.00 B |      0.0601 |           - |           - |               256 B |
|          MobileBannerAdDeserialize |            Hyperion_ |  1,682.39 ns |    NA |         - |      0.2232 |           - |           - |               936 B |
|          MobileBannerAdDeserialize | MessagePack_Official |    400.95 ns |    NA |         - |      0.0629 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |     MessagePack_Span |    430.91 ns |    NA |         - |      0.0625 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |          ProtobufNet |  2,005.10 ns |    NA |         - |      0.1488 |           - |           - |               632 B |
|          MobileBannerAdDeserialize |            SpanJson_ |    630.96 ns |    NA |         - |      0.0687 |           - |           - |               288 B |
|          MobileBannerAdDeserialize |    Typeless_Official |    505.22 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |        Typeless_Span |    504.47 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|          MobileBannerAdDeserialize |            Utf8Json_ |    979.02 ns |    NA |         - |      0.0668 |           - |           - |               288 B |
|     MobileBannerAdImageDeserialize |            Hyperion_ |    619.19 ns |    NA |         - |      0.0887 |           - |           - |               376 B |
|     MobileBannerAdImageDeserialize | MessagePack_Official |    165.32 ns |    NA |         - |      0.0207 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |     MessagePack_Span |    189.22 ns |    NA |         - |      0.0207 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |          ProtobufNet |  1,394.77 ns |    NA |         - |      0.1030 |           - |           - |               432 B |
|     MobileBannerAdImageDeserialize |            SpanJson_ |    270.25 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |    Typeless_Official |    267.99 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |        Typeless_Span |    280.12 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|     MobileBannerAdImageDeserialize |            Utf8Json_ |    423.83 ns |    NA |         - |      0.0205 |           - |           - |                88 B |
|       MobileBannerAdImageSerialize |            Hyperion_ |    905.10 ns |    NA |  100.00 B |      0.1364 |           - |           - |               576 B |
|       MobileBannerAdImageSerialize | MessagePack_Official |    221.82 ns |    NA |   20.00 B |      0.0112 |           - |           - |                48 B |
|       MobileBannerAdImageSerialize |     MessagePack_Span |    177.47 ns |    NA |   20.00 B |      0.0114 |           - |           - |                48 B |
|       MobileBannerAdImageSerialize |          ProtobufNet |    646.92 ns |    NA |   22.00 B |      0.1450 |           - |           - |               608 B |
|       MobileBannerAdImageSerialize |            SpanJson_ |    258.99 ns |    NA |   62.00 B |      0.0205 |           - |           - |                88 B |
|       MobileBannerAdImageSerialize |    Typeless_Official |    399.36 ns |    NA |  100.00 B |      0.0305 |           - |           - |               128 B |
|       MobileBannerAdImageSerialize |        Typeless_Span |    248.15 ns |    NA |  100.00 B |      0.0300 |           - |           - |               128 B |
|       MobileBannerAdImageSerialize |            Utf8Json_ |    224.79 ns |    NA |   62.00 B |      0.0207 |           - |           - |                88 B |
|            MobileBannerAdSerialize |            Hyperion_ |  2,160.99 ns |    NA |  306.00 B |      0.3624 |           - |           - |              1528 B |
|            MobileBannerAdSerialize | MessagePack_Official |    412.95 ns |    NA |   45.00 B |      0.0172 |           - |           - |                72 B |
|            MobileBannerAdSerialize |     MessagePack_Span |    342.02 ns |    NA |   45.00 B |      0.0172 |           - |           - |                72 B |
|            MobileBannerAdSerialize |          ProtobufNet |    971.96 ns |    NA |   49.00 B |      0.1526 |           - |           - |               640 B |
|            MobileBannerAdSerialize |            SpanJson_ |    508.07 ns |    NA |  147.00 B |      0.0410 |           - |           - |               176 B |
|            MobileBannerAdSerialize |    Typeless_Official |    567.87 ns |    NA |  105.00 B |      0.0315 |           - |           - |               136 B |
|            MobileBannerAdSerialize |        Typeless_Span |    478.88 ns |    NA |  105.00 B |      0.0315 |           - |           - |               136 B |
|            MobileBannerAdSerialize |            Utf8Json_ |    471.97 ns |    NA |  147.00 B |      0.0410 |           - |           - |               176 B |
|      MobileCareersJobAdDeserialize |            Hyperion_ |    893.14 ns |    NA |         - |      0.1354 |           - |           - |               568 B |
|      MobileCareersJobAdDeserialize | MessagePack_Official |    424.95 ns |    NA |         - |      0.0648 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |     MessagePack_Span |    454.11 ns |    NA |         - |      0.0644 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |          ProtobufNet |  1,964.50 ns |    NA |         - |      0.2022 |           - |           - |               864 B |
|      MobileCareersJobAdDeserialize |            SpanJson_ |    623.07 ns |    NA |         - |      0.0648 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |    Typeless_Official |    493.98 ns |    NA |         - |      0.0639 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |        Typeless_Span |    528.98 ns |    NA |         - |      0.0639 |           - |           - |               272 B |
|      MobileCareersJobAdDeserialize |            Utf8Json_ |    984.82 ns |    NA |         - |      0.0629 |           - |           - |               272 B |
|        MobileCareersJobAdSerialize |            Hyperion_ |  1,279.34 ns |    NA |  120.00 B |      0.1450 |           - |           - |               616 B |
|        MobileCareersJobAdSerialize | MessagePack_Official |    454.64 ns |    NA |   56.00 B |      0.0186 |           - |           - |                80 B |
|        MobileCareersJobAdSerialize |     MessagePack_Span |    391.18 ns |    NA |   56.00 B |      0.0191 |           - |           - |                80 B |
|        MobileCareersJobAdSerialize |          ProtobufNet |    990.47 ns |    NA |   61.00 B |      0.1526 |           - |           - |               648 B |
|        MobileCareersJobAdSerialize |            SpanJson_ |    529.43 ns |    NA |  158.00 B |      0.0448 |           - |           - |               192 B |
|        MobileCareersJobAdSerialize |    Typeless_Official |    589.40 ns |    NA |  120.00 B |      0.0334 |           - |           - |               144 B |
|        MobileCareersJobAdSerialize |        Typeless_Span |    558.86 ns |    NA |  120.00 B |      0.0334 |           - |           - |               144 B |
|        MobileCareersJobAdSerialize |            Utf8Json_ |    457.03 ns |    NA |  158.00 B |      0.0434 |           - |           - |               184 B |
| MobileCommunityBulletinDeserialize |            Hyperion_ |  2,184.92 ns |    NA |         - |      0.2899 |           - |           - |              1224 B |
| MobileCommunityBulletinDeserialize | MessagePack_Official |    720.14 ns |    NA |         - |      0.1097 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |     MessagePack_Span |    744.14 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |          ProtobufNet |  2,493.98 ns |    NA |         - |      0.2556 |           - |           - |              1080 B |
| MobileCommunityBulletinDeserialize |            SpanJson_ |  1,218.13 ns |    NA |         - |      0.1163 |           - |           - |               488 B |
| MobileCommunityBulletinDeserialize |    Typeless_Official |    826.72 ns |    NA |         - |      0.1106 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |        Typeless_Span |    900.41 ns |    NA |         - |      0.1097 |           - |           - |               464 B |
| MobileCommunityBulletinDeserialize |            Utf8Json_ |  2,144.85 ns |    NA |         - |      0.1144 |           - |           - |               488 B |
|   MobileCommunityBulletinSerialize |            Hyperion_ |  3,092.97 ns |    NA |  315.00 B |      0.3929 |           - |           - |              1656 B |
|   MobileCommunityBulletinSerialize | MessagePack_Official |    680.09 ns |    NA |   88.00 B |      0.0257 |           - |           - |               112 B |
|   MobileCommunityBulletinSerialize |     MessagePack_Span |    636.63 ns |    NA |   88.00 B |      0.0257 |           - |           - |               112 B |
|   MobileCommunityBulletinSerialize |          ProtobufNet |  1,202.45 ns |    NA |   99.00 B |      0.1640 |           - |           - |               688 B |
|   MobileCommunityBulletinSerialize |            SpanJson_ |    847.01 ns |    NA |  359.00 B |      0.0887 |           - |           - |               376 B |
|   MobileCommunityBulletinSerialize |    Typeless_Official |    704.33 ns |    NA |  157.00 B |      0.0429 |           - |           - |               184 B |
|   MobileCommunityBulletinSerialize |        Typeless_Span |    896.95 ns |    NA |  157.00 B |      0.0429 |           - |           - |               184 B |
|   MobileCommunityBulletinSerialize |            Utf8Json_ |    943.98 ns |    NA |  359.00 B |      0.0887 |           - |           - |               376 B |
|              MobileFeedDeserialize |            Hyperion_ | 19,281.34 ns |    NA |         - |      2.4109 |           - |           - |             10160 B |
|              MobileFeedDeserialize | MessagePack_Official |  8,964.54 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |     MessagePack_Span |  8,799.38 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |          ProtobufNet | 15,156.97 ns |    NA |         - |      2.3499 |           - |           - |              9888 B |
|              MobileFeedDeserialize |            SpanJson_ | 12,821.34 ns |    NA |         - |      1.2207 |           - |           - |              5136 B |
|              MobileFeedDeserialize |    Typeless_Official |  8,975.47 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |        Typeless_Span | 10,010.10 ns |    NA |         - |      1.1139 |           - |           - |              4728 B |
|              MobileFeedDeserialize |            Utf8Json_ | 21,341.82 ns |    NA |         - |      1.2207 |           - |           - |              5136 B |
|                MobileFeedSerialize |            Hyperion_ | 29,039.51 ns |    NA |   2.92 KB |      3.6011 |           - |           - |             15160 B |
|                MobileFeedSerialize | MessagePack_Official |  6,267.35 ns |    NA |  811.00 B |      0.1984 |           - |           - |               840 B |
|                MobileFeedSerialize |     MessagePack_Span |  6,361.18 ns |    NA |  811.00 B |      0.1984 |           - |           - |               840 B |
|                MobileFeedSerialize |          ProtobufNet |  5,929.92 ns |    NA |  917.00 B |      0.5112 |           - |           - |              2168 B |
|                MobileFeedSerialize |            SpanJson_ |  9,070.94 ns |    NA |   3.09 KB |      0.7477 |           - |           - |              3200 B |
|                MobileFeedSerialize |    Typeless_Official |  6,782.43 ns |    NA |  867.00 B |      0.2060 |           - |           - |               896 B |
|                MobileFeedSerialize |        Typeless_Span |  6,750.53 ns |    NA |  867.00 B |      0.2060 |           - |           - |               896 B |
|                MobileFeedSerialize |            Utf8Json_ | 10,295.39 ns |    NA |   3.09 KB |      0.7477 |           - |           - |              3200 B |
|         MobileInboxItemDeserialize |            Hyperion_ |  1,127.20 ns |    NA |         - |      0.1717 |           - |           - |               728 B |
|         MobileInboxItemDeserialize | MessagePack_Official |    571.94 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |     MessagePack_Span |    611.11 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |          ProtobufNet |  2,306.86 ns |    NA |         - |      0.2251 |           - |           - |               952 B |
|         MobileInboxItemDeserialize |            SpanJson_ |    919.09 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |    Typeless_Official |    681.82 ns |    NA |         - |      0.0849 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |        Typeless_Span |    697.06 ns |    NA |         - |      0.0858 |           - |           - |               360 B |
|         MobileInboxItemDeserialize |            Utf8Json_ |  1,452.05 ns |    NA |         - |      0.0839 |           - |           - |               360 B |
|           MobileInboxItemSerialize |            Hyperion_ |  1,701.12 ns |    NA |  145.00 B |      0.1717 |           - |           - |               720 B |
|           MobileInboxItemSerialize | MessagePack_Official |    583.59 ns |    NA |   84.00 B |      0.0257 |           - |           - |               112 B |
|           MobileInboxItemSerialize |     MessagePack_Span |    532.30 ns |    NA |   84.00 B |      0.0257 |           - |           - |               112 B |
|           MobileInboxItemSerialize |          ProtobufNet |  1,152.44 ns |    NA |   94.00 B |      0.1602 |           - |           - |               680 B |
|           MobileInboxItemSerialize |            SpanJson_ |    723.29 ns |    NA |  258.00 B |      0.0677 |           - |           - |               288 B |
|           MobileInboxItemSerialize |    Typeless_Official |    729.78 ns |    NA |  145.00 B |      0.0410 |           - |           - |               176 B |
|           MobileInboxItemSerialize |        Typeless_Span |    670.84 ns |    NA |  145.00 B |      0.0420 |           - |           - |               176 B |
|           MobileInboxItemSerialize |            Utf8Json_ |    687.10 ns |    NA |  258.00 B |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |            Hyperion_ |    938.19 ns |    NA |         - |      0.1431 |           - |           - |               600 B |
|         MobilePrivilegeDeserialize | MessagePack_Official |    447.49 ns |    NA |         - |      0.0668 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |     MessagePack_Span |    490.22 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |          ProtobufNet |  2,085.63 ns |    NA |         - |      0.2060 |           - |           - |               872 B |
|         MobilePrivilegeDeserialize |            SpanJson_ |    754.42 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |    Typeless_Official |    551.94 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |        Typeless_Span |    588.74 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|         MobilePrivilegeDeserialize |            Utf8Json_ |  1,184.15 ns |    NA |         - |      0.0668 |           - |           - |               280 B |
|           MobilePrivilegeSerialize |            Hyperion_ |  1,327.68 ns |    NA |  122.00 B |      0.1526 |           - |           - |               648 B |
|           MobilePrivilegeSerialize | MessagePack_Official |    443.63 ns |    NA |   61.00 B |      0.0210 |           - |           - |                88 B |
|           MobilePrivilegeSerialize |     MessagePack_Span |    422.78 ns |    NA |   61.00 B |      0.0205 |           - |           - |                88 B |
|           MobilePrivilegeSerialize |          ProtobufNet |    872.69 ns |    NA |   68.00 B |      0.1554 |           - |           - |               656 B |
|           MobilePrivilegeSerialize |            SpanJson_ |    556.38 ns |    NA |  230.00 B |      0.0601 |           - |           - |               256 B |
|           MobilePrivilegeSerialize |    Typeless_Official |    639.76 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|           MobilePrivilegeSerialize |        Typeless_Span |    565.57 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|           MobilePrivilegeSerialize |            Utf8Json_ |    551.15 ns |    NA |  230.00 B |      0.0601 |           - |           - |               256 B |
|          MobileQuestionDeserialize |            Hyperion_ |  1,633.00 ns |    NA |         - |      0.2155 |           - |           - |               904 B |
|          MobileQuestionDeserialize | MessagePack_Official |    558.66 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|          MobileQuestionDeserialize |     MessagePack_Span |    601.93 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|          MobileQuestionDeserialize |          ProtobufNet |  2,142.87 ns |    NA |         - |      0.1678 |           - |           - |               712 B |
|          MobileQuestionDeserialize |            SpanJson_ |    962.40 ns |    NA |         - |      0.0858 |           - |           - |               368 B |
|          MobileQuestionDeserialize |    Typeless_Official |    706.23 ns |    NA |         - |      0.0811 |           - |           - |               344 B |
|          MobileQuestionDeserialize |        Typeless_Span |    713.68 ns |    NA |         - |      0.0820 |           - |           - |               344 B |
|          MobileQuestionDeserialize |            Utf8Json_ |  1,635.66 ns |    NA |         - |      0.0858 |           - |           - |               368 B |
|            MobileQuestionSerialize |            Hyperion_ |  2,663.59 ns |    NA |  198.00 B |      0.2174 |           - |           - |               928 B |
|            MobileQuestionSerialize | MessagePack_Official |    581.45 ns |    NA |   73.00 B |      0.0238 |           - |           - |               104 B |
|            MobileQuestionSerialize |     MessagePack_Span |    483.07 ns |    NA |   73.00 B |      0.0238 |           - |           - |               104 B |
|            MobileQuestionSerialize |          ProtobufNet |  1,082.40 ns |    NA |   81.00 B |      0.1602 |           - |           - |               672 B |
|            MobileQuestionSerialize |            SpanJson_ |    658.44 ns |    NA |  294.00 B |      0.0753 |           - |           - |               320 B |
|            MobileQuestionSerialize |    Typeless_Official |    699.60 ns |    NA |  133.00 B |      0.0372 |           - |           - |               160 B |
|            MobileQuestionSerialize |        Typeless_Span |    636.50 ns |    NA |  133.00 B |      0.0372 |           - |           - |               160 B |
|            MobileQuestionSerialize |            Utf8Json_ |    737.47 ns |    NA |  294.00 B |      0.0753 |           - |           - |               320 B |
|         MobileRepChangeDeserialize |            Hyperion_ |    827.89 ns |    NA |         - |      0.1221 |           - |           - |               512 B |
|         MobileRepChangeDeserialize | MessagePack_Official |    334.27 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |     MessagePack_Span |    371.57 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |          ProtobufNet |  1,794.39 ns |    NA |         - |      0.1335 |           - |           - |               560 B |
|         MobileRepChangeDeserialize |            SpanJson_ |    526.14 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |    Typeless_Official |    440.90 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |        Typeless_Span |    463.44 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|         MobileRepChangeDeserialize |            Utf8Json_ |    828.67 ns |    NA |         - |      0.0515 |           - |           - |               216 B |
|           MobileRepChangeSerialize |            Hyperion_ |    963.44 ns |    NA |  108.00 B |      0.1431 |           - |           - |               608 B |
|           MobileRepChangeSerialize | MessagePack_Official |    383.68 ns |    NA |   47.00 B |      0.0172 |           - |           - |                72 B |
|           MobileRepChangeSerialize |     MessagePack_Span |    327.30 ns |    NA |   47.00 B |      0.0172 |           - |           - |                72 B |
|           MobileRepChangeSerialize |          ProtobufNet |    950.86 ns |    NA |   52.00 B |      0.1526 |           - |           - |               640 B |
|           MobileRepChangeSerialize |            SpanJson_ |    464.16 ns |    NA |  134.00 B |      0.0377 |           - |           - |               160 B |
|           MobileRepChangeSerialize |    Typeless_Official |    514.65 ns |    NA |  108.00 B |      0.0315 |           - |           - |               136 B |
|           MobileRepChangeSerialize |        Typeless_Span |    487.92 ns |    NA |  108.00 B |      0.0315 |           - |           - |               136 B |
|           MobileRepChangeSerialize |            Utf8Json_ |    409.46 ns |    NA |  134.00 B |      0.0377 |           - |           - |               160 B |
|      MobileUpdateNoticeDeserialize |            Hyperion_ |    596.99 ns |    NA |         - |      0.0906 |           - |           - |               384 B |
|      MobileUpdateNoticeDeserialize | MessagePack_Official |    197.62 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |     MessagePack_Span |    231.88 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |          ProtobufNet |  1,457.00 ns |    NA |         - |      0.1144 |           - |           - |               480 B |
|      MobileUpdateNoticeDeserialize |            SpanJson_ |    333.05 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |    Typeless_Official |    298.97 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |        Typeless_Span |    322.23 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|      MobileUpdateNoticeDeserialize |            Utf8Json_ |    503.35 ns |    NA |         - |      0.0315 |           - |           - |               136 B |
|        MobileUpdateNoticeSerialize |            Hyperion_ |    601.19 ns |    NA |   85.00 B |      0.1268 |           - |           - |               536 B |
|        MobileUpdateNoticeSerialize | MessagePack_Official |    196.46 ns |    NA |   20.00 B |      0.0114 |           - |           - |                48 B |
|        MobileUpdateNoticeSerialize |     MessagePack_Span |    218.09 ns |    NA |   20.00 B |      0.0112 |           - |           - |                48 B |
|        MobileUpdateNoticeSerialize |          ProtobufNet |    803.43 ns |    NA |   22.00 B |      0.1450 |           - |           - |               608 B |
|        MobileUpdateNoticeSerialize |            SpanJson_ |    265.19 ns |    NA |   83.00 B |      0.0262 |           - |           - |               112 B |
|        MobileUpdateNoticeSerialize |    Typeless_Official |    356.35 ns |    NA |   84.00 B |      0.0262 |           - |           - |               112 B |
|        MobileUpdateNoticeSerialize |        Typeless_Span |    284.43 ns |    NA |   84.00 B |      0.0262 |           - |           - |               112 B |
|        MobileUpdateNoticeSerialize |            Utf8Json_ |    203.02 ns |    NA |   83.00 B |      0.0265 |           - |           - |               112 B |
|             NetworkUserDeserialize |            Hyperion_ |  1,885.55 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|             NetworkUserDeserialize | MessagePack_Official |    591.42 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|             NetworkUserDeserialize |     MessagePack_Span |    582.73 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|             NetworkUserDeserialize |          ProtobufNet |  2,519.74 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|             NetworkUserDeserialize |            SpanJson_ |  1,338.06 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|             NetworkUserDeserialize |    Typeless_Official |    752.16 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|             NetworkUserDeserialize |        Typeless_Span |    757.75 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|             NetworkUserDeserialize |            Utf8Json_ |  2,246.16 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|               NetworkUserSerialize |            Hyperion_ |  2,259.68 ns |    NA |  254.00 B |      0.2441 |           - |           - |              1040 B |
|               NetworkUserSerialize | MessagePack_Official |    788.94 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               NetworkUserSerialize |     MessagePack_Span |    628.02 ns |    NA |   91.00 B |      0.0277 |           - |           - |               120 B |
|               NetworkUserSerialize |          ProtobufNet |  1,182.04 ns |    NA |   84.00 B |      0.1602 |           - |           - |               672 B |
|               NetworkUserSerialize |            SpanJson_ |    865.37 ns |    NA |  369.00 B |      0.0944 |           - |           - |               400 B |
|               NetworkUserSerialize |    Typeless_Official |    836.19 ns |    NA |  136.00 B |      0.0401 |           - |           - |               168 B |
|               NetworkUserSerialize |        Typeless_Span |    606.95 ns |    NA |  136.00 B |      0.0372 |           - |           - |               160 B |
|               NetworkUserSerialize |            Utf8Json_ |  1,501.67 ns |    NA |  369.00 B |      0.0935 |           - |           - |               400 B |
|                  NoticeDeserialize |            Hyperion_ |    657.52 ns |    NA |         - |      0.0868 |           - |           - |               368 B |
|                  NoticeDeserialize | MessagePack_Official |    193.67 ns |    NA |         - |      0.0229 |           - |           - |                96 B |
|                  NoticeDeserialize |     MessagePack_Span |    211.32 ns |    NA |         - |      0.0226 |           - |           - |                96 B |
|                  NoticeDeserialize |          ProtobufNet |  1,536.23 ns |    NA |         - |      0.1030 |           - |           - |               440 B |
|                  NoticeDeserialize |            SpanJson_ |    428.41 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|                  NoticeDeserialize |    Typeless_Official |    320.97 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|                  NoticeDeserialize |        Typeless_Span |    321.55 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|                  NoticeDeserialize |            Utf8Json_ |    671.76 ns |    NA |         - |      0.0219 |           - |           - |                96 B |
|                    NoticeSerialize |            Hyperion_ |    935.10 ns |    NA |   86.00 B |      0.1326 |           - |           - |               560 B |
|                    NoticeSerialize | MessagePack_Official |    245.87 ns |    NA |   30.00 B |      0.0129 |           - |           - |                56 B |
|                    NoticeSerialize |     MessagePack_Span |    243.05 ns |    NA |   30.00 B |      0.0129 |           - |           - |                56 B |
|                    NoticeSerialize |          ProtobufNet |    866.00 ns |    NA |   24.00 B |      0.1450 |           - |           - |               608 B |
|                    NoticeSerialize |            SpanJson_ |    357.88 ns |    NA |   98.00 B |      0.0300 |           - |           - |               128 B |
|                    NoticeSerialize |    Typeless_Official |    297.25 ns |    NA |   85.00 B |      0.0262 |           - |           - |               112 B |
|                    NoticeSerialize |        Typeless_Span |    302.96 ns |    NA |   85.00 B |      0.0262 |           - |           - |               112 B |
|                    NoticeSerialize |            Utf8Json_ |    418.42 ns |    NA |   98.00 B |      0.0300 |           - |           - |               128 B |
|            NotificationDeserialize |            Hyperion_ |  5,146.79 ns |    NA |         - |      0.7172 |           - |           - |              3016 B |
|            NotificationDeserialize | MessagePack_Official |  2,086.31 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |     MessagePack_Span |  2,225.05 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |          ProtobufNet |  5,773.05 ns |    NA |         - |      0.8926 |           - |           - |              3752 B |
|            NotificationDeserialize |            SpanJson_ |  3,874.01 ns |    NA |         - |      0.3662 |           - |           - |              1544 B |
|            NotificationDeserialize |    Typeless_Official |  2,385.77 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |        Typeless_Span |  2,584.88 ns |    NA |         - |      0.3471 |           - |           - |              1472 B |
|            NotificationDeserialize |            Utf8Json_ |  6,507.37 ns |    NA |         - |      0.3662 |           - |           - |              1544 B |
|              NotificationSerialize |            Hyperion_ |  6,853.79 ns |    NA |  850.00 B |      0.8698 |           - |           - |              3656 B |
|              NotificationSerialize | MessagePack_Official |  1,852.84 ns |    NA |  249.00 B |      0.0668 |           - |           - |               280 B |
|              NotificationSerialize |     MessagePack_Span |  2,040.66 ns |    NA |  249.00 B |      0.0648 |           - |           - |               280 B |
|              NotificationSerialize |          ProtobufNet |  2,309.87 ns |    NA |  246.00 B |      0.1945 |           - |           - |               832 B |
|              NotificationSerialize |            SpanJson_ |  2,531.80 ns |    NA |  858.00 B |      0.2098 |           - |           - |               896 B |
|              NotificationSerialize |    Typeless_Official |  1,821.02 ns |    NA |  283.00 B |      0.0725 |           - |           - |               312 B |
|              NotificationSerialize |        Typeless_Span |  1,946.16 ns |    NA |  283.00 B |      0.0725 |           - |           - |               312 B |
|              NotificationSerialize |            Utf8Json_ |  3,165.81 ns |    NA |  858.00 B |      0.2098 |           - |           - |               888 B |
|        OriginalQuestionDeserialize |            Hyperion_ |    685.72 ns |    NA |         - |      0.0982 |           - |           - |               416 B |
|        OriginalQuestionDeserialize | MessagePack_Official |    196.97 ns |    NA |         - |      0.0229 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |     MessagePack_Span |    221.56 ns |    NA |         - |      0.0226 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |          ProtobufNet |  1,487.23 ns |    NA |         - |      0.1030 |           - |           - |               440 B |
|        OriginalQuestionDeserialize |            SpanJson_ |    342.11 ns |    NA |         - |      0.0229 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |    Typeless_Official |    311.66 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |        Typeless_Span |    320.68 ns |    NA |         - |      0.0224 |           - |           - |                96 B |
|        OriginalQuestionDeserialize |            Utf8Json_ |    548.55 ns |    NA |         - |      0.0229 |           - |           - |                96 B |
|          OriginalQuestionSerialize |            Hyperion_ |    776.52 ns |    NA |  110.00 B |      0.1440 |           - |           - |               608 B |
|          OriginalQuestionSerialize | MessagePack_Official |    196.23 ns |    NA |   25.00 B |      0.0134 |           - |           - |                56 B |
|          OriginalQuestionSerialize |     MessagePack_Span |    199.59 ns |    NA |   25.00 B |      0.0131 |           - |           - |                56 B |
|          OriginalQuestionSerialize |          ProtobufNet |    815.48 ns |    NA |   28.00 B |      0.1469 |           - |           - |               616 B |
|          OriginalQuestionSerialize |            SpanJson_ |    282.14 ns |    NA |  100.00 B |      0.0300 |           - |           - |               128 B |
|          OriginalQuestionSerialize |    Typeless_Official |    411.67 ns |    NA |  110.00 B |      0.0324 |           - |           - |               136 B |
|          OriginalQuestionSerialize |        Typeless_Span |    286.01 ns |    NA |  110.00 B |      0.0319 |           - |           - |               136 B |
|          OriginalQuestionSerialize |            Utf8Json_ |    279.35 ns |    NA |  100.00 B |      0.0305 |           - |           - |               128 B |
|                    PostDeserialize |            Hyperion_ |  7,122.68 ns |    NA |         - |      0.9003 |           - |           - |              3784 B |
|                    PostDeserialize | MessagePack_Official |  3,378.00 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |     MessagePack_Span |  3,429.24 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |          ProtobufNet |  7,862.48 ns |    NA |         - |      0.9460 |           - |           - |              4000 B |
|                    PostDeserialize |            SpanJson_ |  6,255.05 ns |    NA |         - |      0.4196 |           - |           - |              1792 B |
|                    PostDeserialize |    Typeless_Official |  3,542.74 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |        Typeless_Span |  3,800.34 ns |    NA |         - |      0.4196 |           - |           - |              1768 B |
|                    PostDeserialize |            Utf8Json_ | 11,034.43 ns |    NA |         - |      0.4272 |           - |           - |              1792 B |
|                      PostSerialize |            Hyperion_ | 10,161.17 ns |    NA |  845.00 B |      1.0223 |           - |           - |              4312 B |
|                      PostSerialize | MessagePack_Official |  3,009.41 ns |    NA |  415.00 B |      0.1030 |           - |           - |               440 B |
|                      PostSerialize |     MessagePack_Span |  2,942.42 ns |    NA |  415.00 B |      0.1030 |           - |           - |               440 B |
|                      PostSerialize |          ProtobufNet |  3,504.83 ns |    NA |  453.00 B |      0.2975 |           - |           - |              1256 B |
|                      PostSerialize |            SpanJson_ |  4,091.67 ns |    NA |   1.65 KB |      0.4044 |           - |           - |              1704 B |
|                      PostSerialize |    Typeless_Official |  2,885.62 ns |    NA |  441.00 B |      0.1068 |           - |           - |               464 B |
|                      PostSerialize |        Typeless_Span |  2,951.54 ns |    NA |  441.00 B |      0.1106 |           - |           - |               472 B |
|                      PostSerialize |            Utf8Json_ |  5,575.20 ns |    NA |   1.65 KB |      0.4044 |           - |           - |              1712 B |
|               PrivilegeDeserialize |            Hyperion_ |    601.82 ns |    NA |         - |      0.0887 |           - |           - |               376 B |
|               PrivilegeDeserialize | MessagePack_Official |    203.82 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|               PrivilegeDeserialize |     MessagePack_Span |    235.61 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|               PrivilegeDeserialize |          ProtobufNet |  1,586.19 ns |    NA |         - |      0.1144 |           - |           - |               480 B |
|               PrivilegeDeserialize |            SpanJson_ |    330.11 ns |    NA |         - |      0.0324 |           - |           - |               136 B |
|               PrivilegeDeserialize |    Typeless_Official |    318.25 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|               PrivilegeDeserialize |        Typeless_Span |    329.61 ns |    NA |         - |      0.0319 |           - |           - |               136 B |
|               PrivilegeDeserialize |            Utf8Json_ |    505.31 ns |    NA |         - |      0.0315 |           - |           - |               136 B |
|                 PrivilegeSerialize |            Hyperion_ |    800.29 ns |    NA |   79.00 B |      0.1249 |           - |           - |               528 B |
|                 PrivilegeSerialize | MessagePack_Official |    195.27 ns |    NA |   24.00 B |      0.0114 |           - |           - |                48 B |
|                 PrivilegeSerialize |     MessagePack_Span |    215.01 ns |    NA |   24.00 B |      0.0112 |           - |           - |                48 B |
|                 PrivilegeSerialize |          ProtobufNet |    694.38 ns |    NA |   26.00 B |      0.1459 |           - |           - |               616 B |
|                 PrivilegeSerialize |            SpanJson_ |    313.72 ns |    NA |   81.00 B |      0.0267 |           - |           - |               112 B |
|                 PrivilegeSerialize |    Typeless_Official |    447.45 ns |    NA |   79.00 B |      0.0248 |           - |           - |               104 B |
|                 PrivilegeSerialize |        Typeless_Span |    285.32 ns |    NA |   79.00 B |      0.0243 |           - |           - |               104 B |
|                 PrivilegeSerialize |            Utf8Json_ |    221.84 ns |    NA |   81.00 B |      0.0246 |           - |           - |               104 B |
|                QuestionDeserialize |            Hyperion_ | 27,819.54 ns |    NA |         - |      3.3569 |           - |           - |             14160 B |
|                QuestionDeserialize | MessagePack_Official | 15,167.81 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |     MessagePack_Span | 15,486.25 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |          ProtobufNet | 27,779.00 ns |    NA |         - |      3.0518 |           - |           - |             12888 B |
|                QuestionDeserialize |            SpanJson_ | 28,384.21 ns |    NA |         - |      1.9226 |           - |           - |              8136 B |
|                QuestionDeserialize |    Typeless_Official | 16,232.44 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |        Typeless_Span | 16,581.07 ns |    NA |         - |      1.8616 |           - |           - |              7824 B |
|                QuestionDeserialize |            Utf8Json_ | 44,609.54 ns |    NA |         - |      1.8921 |           - |           - |              8136 B |
|                  QuestionSerialize |            Hyperion_ | 43,193.28 ns |    NA |   3.15 KB |      3.9063 |           - |           - |             16560 B |
|                  QuestionSerialize | MessagePack_Official | 15,749.05 ns |    NA |   1.60 KB |      0.3967 |           - |           - |              1672 B |
|                  QuestionSerialize |     MessagePack_Span | 12,912.56 ns |    NA |   1.60 KB |      0.3967 |           - |           - |              1672 B |
|                  QuestionSerialize |          ProtobufNet | 12,397.82 ns |    NA |   1.68 KB |      1.4954 |           - |           - |              6336 B |
|                  QuestionSerialize |            SpanJson_ | 18,788.80 ns |    NA |   6.18 KB |      1.4954 |           - |           - |              6368 B |
|                  QuestionSerialize |    Typeless_Official | 12,176.37 ns |    NA |   1.52 KB |      0.3662 |           - |           - |              1584 B |
|                  QuestionSerialize |        Typeless_Span | 11,956.71 ns |    NA |   1.52 KB |      0.3662 |           - |           - |              1576 B |
|                  QuestionSerialize |            Utf8Json_ | 24,517.53 ns |    NA |   6.18 KB |      1.4954 |           - |           - |              6360 B |
|        QuestionTimelineDeserialize |            Hyperion_ |  3,551.51 ns |    NA |         - |      0.4539 |           - |           - |              1912 B |
|        QuestionTimelineDeserialize | MessagePack_Official |  1,336.60 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |     MessagePack_Span |  1,485.83 ns |    NA |         - |      0.1621 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |          ProtobufNet |  3,959.50 ns |    NA |         - |      0.2975 |           - |           - |              1272 B |
|        QuestionTimelineDeserialize |            SpanJson_ |  2,564.22 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |    Typeless_Official |  1,469.00 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |        Typeless_Span |  1,456.00 ns |    NA |         - |      0.1621 |           - |           - |               680 B |
|        QuestionTimelineDeserialize |            Utf8Json_ |  4,413.77 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|          QuestionTimelineSerialize |            Hyperion_ |  4,298.17 ns |    NA |  477.00 B |      0.5035 |           - |           - |              2136 B |
|          QuestionTimelineSerialize | MessagePack_Official |  1,751.98 ns |    NA |  172.00 B |      0.0477 |           - |           - |               200 B |
|          QuestionTimelineSerialize |     MessagePack_Span |  1,236.01 ns |    NA |  172.00 B |      0.0458 |           - |           - |               200 B |
|          QuestionTimelineSerialize |          ProtobufNet |  1,742.97 ns |    NA |  195.00 B |      0.1850 |           - |           - |               776 B |
|          QuestionTimelineSerialize |            SpanJson_ |  1,659.53 ns |    NA |  727.00 B |      0.1774 |           - |           - |               752 B |
|          QuestionTimelineSerialize |    Typeless_Official |  1,301.87 ns |    NA |  228.00 B |      0.0591 |           - |           - |               256 B |
|          QuestionTimelineSerialize |        Typeless_Span |  1,220.49 ns |    NA |  228.00 B |      0.0591 |           - |           - |               256 B |
|          QuestionTimelineSerialize |            Utf8Json_ |  2,246.33 ns |    NA |  727.00 B |      0.1793 |           - |           - |               768 B |
|             RelatedSiteDeserialize |            Hyperion_ |    940.13 ns |    NA |         - |      0.1364 |           - |           - |               576 B |
|             RelatedSiteDeserialize | MessagePack_Official |    258.54 ns |    NA |         - |      0.0453 |           - |           - |               192 B |
|             RelatedSiteDeserialize |     MessagePack_Span |    308.28 ns |    NA |         - |      0.0453 |           - |           - |               192 B |
|             RelatedSiteDeserialize |          ProtobufNet |  1,703.55 ns |    NA |         - |      0.1278 |           - |           - |               536 B |
|             RelatedSiteDeserialize |            SpanJson_ |    428.58 ns |    NA |         - |      0.0453 |           - |           - |               192 B |
|             RelatedSiteDeserialize |    Typeless_Official |    392.45 ns |    NA |         - |      0.0458 |           - |           - |               192 B |
|             RelatedSiteDeserialize |        Typeless_Span |    411.47 ns |    NA |         - |      0.0458 |           - |           - |               192 B |
|             RelatedSiteDeserialize |            Utf8Json_ |    702.60 ns |    NA |         - |      0.0448 |           - |           - |               192 B |
|               RelatedSiteSerialize |            Hyperion_ |    865.50 ns |    NA |  170.00 B |      0.1593 |           - |           - |               672 B |
|               RelatedSiteSerialize | MessagePack_Official |    248.74 ns |    NA |   29.00 B |      0.0129 |           - |           - |                56 B |
|               RelatedSiteSerialize |     MessagePack_Span |    280.73 ns |    NA |   29.00 B |      0.0129 |           - |           - |                56 B |
|               RelatedSiteSerialize |          ProtobufNet |    890.87 ns |    NA |   32.00 B |      0.1469 |           - |           - |               616 B |
|               RelatedSiteSerialize |            SpanJson_ |    358.06 ns |    NA |   91.00 B |      0.0281 |           - |           - |               120 B |
|               RelatedSiteSerialize |    Typeless_Official |    337.44 ns |    NA |   91.00 B |      0.0281 |           - |           - |               120 B |
|               RelatedSiteSerialize |        Typeless_Span |    351.59 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|               RelatedSiteSerialize |            Utf8Json_ |    296.69 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|              ReputationDeserialize |            Hyperion_ |  1,521.04 ns |    NA |         - |      0.1869 |           - |           - |               784 B |
|              ReputationDeserialize | MessagePack_Official |    371.65 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|              ReputationDeserialize |     MessagePack_Span |    395.33 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|              ReputationDeserialize |          ProtobufNet |  1,864.89 ns |    NA |         - |      0.1259 |           - |           - |               528 B |
|              ReputationDeserialize |            SpanJson_ |    809.47 ns |    NA |         - |      0.0429 |           - |           - |               184 B |
|              ReputationDeserialize |    Typeless_Official |    512.08 ns |    NA |         - |      0.0429 |           - |           - |               184 B |
|              ReputationDeserialize |        Typeless_Span |    548.81 ns |    NA |         - |      0.0429 |           - |           - |               184 B |
|              ReputationDeserialize |            Utf8Json_ |  1,397.44 ns |    NA |         - |      0.0420 |           - |           - |               184 B |
|       ReputationHistoryDeserialize |            Hyperion_ |  1,015.13 ns |    NA |         - |      0.1297 |           - |           - |               552 B |
|       ReputationHistoryDeserialize | MessagePack_Official |    204.00 ns |    NA |         - |      0.0153 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |     MessagePack_Span |    217.60 ns |    NA |         - |      0.0150 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |          ProtobufNet |  1,092.69 ns |    NA |         - |      0.0458 |           - |           - |               192 B |
|       ReputationHistoryDeserialize |            SpanJson_ |    599.67 ns |    NA |         - |      0.0153 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |    Typeless_Official |    329.57 ns |    NA |         - |      0.0148 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |        Typeless_Span |    321.53 ns |    NA |         - |      0.0148 |           - |           - |                64 B |
|       ReputationHistoryDeserialize |            Utf8Json_ |    993.72 ns |    NA |         - |      0.0134 |           - |           - |                64 B |
|         ReputationHistorySerialize |            Hyperion_ |  1,072.11 ns |    NA |  176.00 B |      0.1812 |           - |           - |               768 B |
|         ReputationHistorySerialize | MessagePack_Official |    265.72 ns |    NA |   32.00 B |      0.0129 |           - |           - |                56 B |
|         ReputationHistorySerialize |     MessagePack_Span |    244.10 ns |    NA |   32.00 B |      0.0129 |           - |           - |                56 B |
|         ReputationHistorySerialize |          ProtobufNet |    797.39 ns |    NA |   28.00 B |      0.1469 |           - |           - |               616 B |
|         ReputationHistorySerialize |            SpanJson_ |    387.35 ns |    NA |  166.00 B |      0.0472 |           - |           - |               200 B |
|         ReputationHistorySerialize |    Typeless_Official |    388.68 ns |    NA |   89.00 B |      0.0286 |           - |           - |               120 B |
|         ReputationHistorySerialize |        Typeless_Span |    286.62 ns |    NA |   89.00 B |      0.0281 |           - |           - |               120 B |
|         ReputationHistorySerialize |            Utf8Json_ |    635.44 ns |    NA |  166.00 B |      0.0458 |           - |           - |               192 B |
|                ReputationSerialize |            Hyperion_ |  1,541.66 ns |    NA |  212.00 B |      0.2079 |           - |           - |               880 B |
|                ReputationSerialize | MessagePack_Official |    576.17 ns |    NA |   51.00 B |      0.0181 |           - |           - |                80 B |
|                ReputationSerialize |     MessagePack_Span |    410.51 ns |    NA |   51.00 B |      0.0186 |           - |           - |                80 B |
|                ReputationSerialize |          ProtobufNet |    850.88 ns |    NA |   48.00 B |      0.1526 |           - |           - |               640 B |
|                ReputationSerialize |            SpanJson_ |    563.37 ns |    NA |  202.00 B |      0.0544 |           - |           - |               232 B |
|                ReputationSerialize |    Typeless_Official |    595.90 ns |    NA |  101.00 B |      0.0296 |           - |           - |               128 B |
|                ReputationSerialize |        Typeless_Span |    446.18 ns |    NA |  101.00 B |      0.0300 |           - |           - |               128 B |
|                ReputationSerialize |            Utf8Json_ |    878.26 ns |    NA |  202.00 B |      0.0563 |           - |           - |               240 B |
|                RevisionDeserialize |            Hyperion_ |  4,062.66 ns |    NA |         - |      0.5188 |           - |           - |              2192 B |
|                RevisionDeserialize | MessagePack_Official |  1,453.83 ns |    NA |         - |      0.2232 |           - |           - |               944 B |
|                RevisionDeserialize |     MessagePack_Span |  1,643.28 ns |    NA |         - |      0.2251 |           - |           - |               944 B |
|                RevisionDeserialize |          ProtobufNet |  4,207.72 ns |    NA |         - |      0.4959 |           - |           - |              2112 B |
|                RevisionDeserialize |            SpanJson_ |  2,544.41 ns |    NA |         - |      0.2365 |           - |           - |               992 B |
|                RevisionDeserialize |    Typeless_Official |  1,766.68 ns |    NA |         - |      0.2251 |           - |           - |               944 B |
|                RevisionDeserialize |        Typeless_Span |  1,706.30 ns |    NA |         - |      0.2251 |           - |           - |               944 B |
|                RevisionDeserialize |            Utf8Json_ |  4,498.60 ns |    NA |         - |      0.2289 |           - |           - |               992 B |
|                  RevisionSerialize |            Hyperion_ |  5,655.99 ns |    NA |  572.00 B |      0.7935 |           - |           - |              3336 B |
|                  RevisionSerialize | MessagePack_Official |  1,681.33 ns |    NA |  166.00 B |      0.0458 |           - |           - |               192 B |
|                  RevisionSerialize |     MessagePack_Span |  1,402.33 ns |    NA |  166.00 B |      0.0458 |           - |           - |               192 B |
|                  RevisionSerialize |          ProtobufNet |  1,755.73 ns |    NA |  179.00 B |      0.1812 |           - |           - |               768 B |
|                  RevisionSerialize |            SpanJson_ |  1,712.63 ns |    NA |  624.00 B |      0.1545 |           - |           - |               656 B |
|                  RevisionSerialize |    Typeless_Official |  1,514.49 ns |    NA |  214.00 B |      0.0553 |           - |           - |               240 B |
|                  RevisionSerialize |        Typeless_Span |  1,434.92 ns |    NA |  214.00 B |      0.0572 |           - |           - |               240 B |
|                  RevisionSerialize |            Utf8Json_ |  2,249.58 ns |    NA |  624.00 B |      0.1564 |           - |           - |               656 B |
|           SearchExcerptDeserialize |            Hyperion_ |  4,626.67 ns |    NA |         - |      0.5798 |           - |           - |              2448 B |
|           SearchExcerptDeserialize | MessagePack_Official |  1,887.93 ns |    NA |         - |      0.2346 |           - |           - |               992 B |
|           SearchExcerptDeserialize |     MessagePack_Span |  1,966.72 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|           SearchExcerptDeserialize |          ProtobufNet |  5,427.44 ns |    NA |         - |      0.5035 |           - |           - |              2136 B |
|           SearchExcerptDeserialize |            SpanJson_ |  3,823.98 ns |    NA |         - |      0.2365 |           - |           - |              1016 B |
|           SearchExcerptDeserialize |    Typeless_Official |  2,185.43 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|           SearchExcerptDeserialize |        Typeless_Span |  2,277.40 ns |    NA |         - |      0.2327 |           - |           - |               992 B |
|           SearchExcerptDeserialize |            Utf8Json_ |  6,640.49 ns |    NA |         - |      0.2365 |           - |           - |              1016 B |
|             SearchExcerptSerialize |            Hyperion_ |  6,325.98 ns |    NA |  603.00 B |      0.8392 |           - |           - |              3544 B |
|             SearchExcerptSerialize | MessagePack_Official |  1,868.80 ns |    NA |  259.00 B |      0.0687 |           - |           - |               288 B |
|             SearchExcerptSerialize |     MessagePack_Span |  1,849.95 ns |    NA |  259.00 B |      0.0668 |           - |           - |               288 B |
|             SearchExcerptSerialize |          ProtobufNet |  2,261.66 ns |    NA |  255.00 B |      0.1984 |           - |           - |               840 B |
|             SearchExcerptSerialize |            SpanJson_ |  2,454.51 ns |    NA | 1013.00 B |      0.2441 |           - |           - |              1032 B |
|             SearchExcerptSerialize |    Typeless_Official |  1,737.85 ns |    NA |  288.00 B |      0.0725 |           - |           - |               312 B |
|             SearchExcerptSerialize |        Typeless_Span |  1,798.27 ns |    NA |  288.00 B |      0.0725 |           - |           - |               312 B |
|             SearchExcerptSerialize |            Utf8Json_ |  3,735.10 ns |    NA | 1013.00 B |      0.2441 |           - |           - |              1032 B |
|             ShallowUserDeserialize |            Hyperion_ |  1,643.84 ns |    NA |         - |      0.2155 |           - |           - |               904 B |
|             ShallowUserDeserialize | MessagePack_Official |    490.12 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |     MessagePack_Span |    530.72 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |          ProtobufNet |  2,073.46 ns |    NA |         - |      0.1411 |           - |           - |               608 B |
|             ShallowUserDeserialize |            SpanJson_ |    846.80 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |    Typeless_Official |    585.05 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |        Typeless_Span |    604.08 ns |    NA |         - |      0.0620 |           - |           - |               264 B |
|             ShallowUserDeserialize |            Utf8Json_ |  1,481.55 ns |    NA |         - |      0.0610 |           - |           - |               264 B |
|               ShallowUserSerialize |            Hyperion_ |  1,855.13 ns |    NA |  233.00 B |      0.2193 |           - |           - |               928 B |
|               ShallowUserSerialize | MessagePack_Official |    469.21 ns |    NA |   60.00 B |      0.0205 |           - |           - |                88 B |
|               ShallowUserSerialize |     MessagePack_Span |    462.33 ns |    NA |   60.00 B |      0.0205 |           - |           - |                88 B |
|               ShallowUserSerialize |          ProtobufNet |    981.04 ns |    NA |   69.00 B |      0.1545 |           - |           - |               656 B |
|               ShallowUserSerialize |            SpanJson_ |    618.64 ns |    NA |  240.00 B |      0.0620 |           - |           - |               264 B |
|               ShallowUserSerialize |    Typeless_Official |    678.34 ns |    NA |  117.00 B |      0.0334 |           - |           - |               144 B |
|               ShallowUserSerialize |        Typeless_Span |    561.72 ns |    NA |  117.00 B |      0.0334 |           - |           - |               144 B |
|               ShallowUserSerialize |            Utf8Json_ |    690.84 ns |    NA |  240.00 B |      0.0639 |           - |           - |               272 B |
|                    SiteDeserialize |            Hyperion_ |  4,214.34 ns |    NA |         - |      0.5875 |           - |           - |              2488 B |
|                    SiteDeserialize | MessagePack_Official |  1,848.33 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |     MessagePack_Span |  1,940.90 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |          ProtobufNet |  5,067.95 ns |    NA |         - |      0.8621 |           - |           - |              3632 B |
|                    SiteDeserialize |            SpanJson_ |  3,181.30 ns |    NA |         - |      0.3357 |           - |           - |              1424 B |
|                    SiteDeserialize |    Typeless_Official |  2,026.01 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |        Typeless_Span |  2,134.35 ns |    NA |         - |      0.3204 |           - |           - |              1352 B |
|                    SiteDeserialize |            Utf8Json_ |  5,066.42 ns |    NA |         - |      0.3357 |           - |           - |              1424 B |
|                      SiteSerialize |            Hyperion_ |  5,306.93 ns |    NA |  701.00 B |      0.7858 |           - |           - |              3312 B |
|                      SiteSerialize | MessagePack_Official |  1,620.22 ns |    NA |  217.00 B |      0.0591 |           - |           - |               248 B |
|                      SiteSerialize |     MessagePack_Span |  1,720.83 ns |    NA |  217.00 B |      0.0591 |           - |           - |               248 B |
|                      SiteSerialize |          ProtobufNet |  2,230.41 ns |    NA |  215.00 B |      0.1869 |           - |           - |               800 B |
|                      SiteSerialize |            SpanJson_ |  2,186.21 ns |    NA |  711.00 B |      0.1717 |           - |           - |               736 B |
|                      SiteSerialize |    Typeless_Official |  1,565.12 ns |    NA |  254.00 B |      0.0668 |           - |           - |               280 B |
|                      SiteSerialize |        Typeless_Span |  1,719.18 ns |    NA |  254.00 B |      0.0648 |           - |           - |               280 B |
|                      SiteSerialize |            Utf8Json_ |  2,379.50 ns |    NA |  711.00 B |      0.1755 |           - |           - |               736 B |
|                 StylingDeserialize |            Hyperion_ |    600.04 ns |    NA |         - |      0.0963 |           - |           - |               408 B |
|                 StylingDeserialize | MessagePack_Official |    253.47 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|                 StylingDeserialize |     MessagePack_Span |    279.83 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|                 StylingDeserialize |          ProtobufNet |  1,540.17 ns |    NA |         - |      0.1259 |           - |           - |               528 B |
|                 StylingDeserialize |            SpanJson_ |    386.18 ns |    NA |         - |      0.0434 |           - |           - |               184 B |
|                 StylingDeserialize |    Typeless_Official |    353.28 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|                 StylingDeserialize |        Typeless_Span |    369.41 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|                 StylingDeserialize |            Utf8Json_ |    567.70 ns |    NA |         - |      0.0439 |           - |           - |               184 B |
|                   StylingSerialize |            Hyperion_ |    724.37 ns |    NA |   91.00 B |      0.1230 |           - |           - |               520 B |
|                   StylingSerialize | MessagePack_Official |    310.43 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|                   StylingSerialize |     MessagePack_Span |    254.13 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|                   StylingSerialize |          ProtobufNet |    871.06 ns |    NA |   30.00 B |      0.1469 |           - |           - |               616 B |
|                   StylingSerialize |            SpanJson_ |    322.93 ns |    NA |   93.00 B |      0.0286 |           - |           - |               120 B |
|                   StylingSerialize |    Typeless_Official |    314.38 ns |    NA |   91.00 B |      0.0281 |           - |           - |               120 B |
|                   StylingSerialize |        Typeless_Span |    334.60 ns |    NA |   91.00 B |      0.0286 |           - |           - |               120 B |
|                   StylingSerialize |            Utf8Json_ |    221.52 ns |    NA |   93.00 B |      0.0284 |           - |           - |               120 B |
|           SuggestedEditDeserialize |            Hyperion_ |  3,376.41 ns |    NA |         - |      0.4234 |           - |           - |              1784 B |
|           SuggestedEditDeserialize | MessagePack_Official |  1,122.52 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |     MessagePack_Span |  1,204.78 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |          ProtobufNet |  3,434.85 ns |    NA |         - |      0.3014 |           - |           - |              1272 B |
|           SuggestedEditDeserialize |            SpanJson_ |  2,228.21 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|           SuggestedEditDeserialize |    Typeless_Official |  1,410.87 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |        Typeless_Span |  1,363.98 ns |    NA |         - |      0.1545 |           - |           - |               656 B |
|           SuggestedEditDeserialize |            Utf8Json_ |  4,020.15 ns |    NA |         - |      0.1602 |           - |           - |               680 B |
|             SuggestedEditSerialize |            Hyperion_ |  4,295.19 ns |    NA |  489.00 B |      0.4883 |           - |           - |              2072 B |
|             SuggestedEditSerialize | MessagePack_Official |  1,121.41 ns |    NA |  154.00 B |      0.0420 |           - |           - |               184 B |
|             SuggestedEditSerialize |     MessagePack_Span |  1,123.60 ns |    NA |  154.00 B |      0.0420 |           - |           - |               184 B |
|             SuggestedEditSerialize |          ProtobufNet |  1,643.22 ns |    NA |  150.00 B |      0.1736 |           - |           - |               736 B |
|             SuggestedEditSerialize |            SpanJson_ |  1,460.80 ns |    NA |  568.00 B |      0.1411 |           - |           - |               592 B |
|             SuggestedEditSerialize |    Typeless_Official |  1,252.26 ns |    NA |  195.00 B |      0.0515 |           - |           - |               224 B |
|             SuggestedEditSerialize |        Typeless_Span |  1,188.07 ns |    NA |  195.00 B |      0.0515 |           - |           - |               224 B |
|             SuggestedEditSerialize |            Utf8Json_ |  2,223.45 ns |    NA |  568.00 B |      0.1411 |           - |           - |               592 B |
|                     TagDeserialize |            Hyperion_ |  1,426.29 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                     TagDeserialize | MessagePack_Official |    438.23 ns |    NA |         - |      0.0610 |           - |           - |               256 B |
|                     TagDeserialize |     MessagePack_Span |    450.54 ns |    NA |         - |      0.0606 |           - |           - |               256 B |
|                     TagDeserialize |          ProtobufNet |  1,972.60 ns |    NA |         - |      0.1488 |           - |           - |               624 B |
|                     TagDeserialize |            SpanJson_ |    794.82 ns |    NA |         - |      0.0658 |           - |           - |               280 B |
|                     TagDeserialize |    Typeless_Official |    565.63 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|                     TagDeserialize |        Typeless_Span |    562.90 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|                     TagDeserialize |            Utf8Json_ |  1,453.69 ns |    NA |         - |      0.0648 |           - |           - |               280 B |
|                TagScoreDeserialize |            Hyperion_ |  2,019.20 ns |    NA |         - |      0.2518 |           - |           - |              1064 B |
|                TagScoreDeserialize | MessagePack_Official |    598.07 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |     MessagePack_Span |    604.68 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |          ProtobufNet |  2,221.62 ns |    NA |         - |      0.1526 |           - |           - |               648 B |
|                TagScoreDeserialize |            SpanJson_ |  1,053.82 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |    Typeless_Official |    681.51 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |        Typeless_Span |    700.46 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                TagScoreDeserialize |            Utf8Json_ |  1,756.64 ns |    NA |         - |      0.0725 |           - |           - |               304 B |
|                  TagScoreSerialize |            Hyperion_ |  2,366.89 ns |    NA |  298.00 B |      0.3853 |           - |           - |              1624 B |
|                  TagScoreSerialize | MessagePack_Official |    727.89 ns |    NA |   71.00 B |      0.0219 |           - |           - |                96 B |
|                  TagScoreSerialize |     MessagePack_Span |    538.30 ns |    NA |   71.00 B |      0.0219 |           - |           - |                96 B |
|                  TagScoreSerialize |          ProtobufNet |  1,095.90 ns |    NA |   83.00 B |      0.1602 |           - |           - |               672 B |
|                  TagScoreSerialize |            SpanJson_ |    702.65 ns |    NA |  287.00 B |      0.0753 |           - |           - |               320 B |
|                  TagScoreSerialize |    Typeless_Official |    695.87 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|                  TagScoreSerialize |        Typeless_Span |    616.61 ns |    NA |  125.00 B |      0.0353 |           - |           - |               152 B |
|                  TagScoreSerialize |            Utf8Json_ |    887.84 ns |    NA |  287.00 B |      0.0753 |           - |           - |               320 B |
|                       TagSerialize |            Hyperion_ |  2,212.60 ns |    NA |  158.00 B |      0.1984 |           - |           - |               840 B |
|                       TagSerialize | MessagePack_Official |    439.11 ns |    NA |   48.00 B |      0.0172 |           - |           - |                72 B |
|                       TagSerialize |     MessagePack_Span |    442.18 ns |    NA |   48.00 B |      0.0167 |           - |           - |                72 B |
|                       TagSerialize |          ProtobufNet |  1,006.05 ns |    NA |   46.00 B |      0.1507 |           - |           - |               632 B |
|                       TagSerialize |            SpanJson_ |    533.22 ns |    NA |  205.00 B |      0.0544 |           - |           - |               232 B |
|                       TagSerialize |    Typeless_Official |    556.41 ns |    NA |   91.00 B |      0.0277 |           - |           - |               120 B |
|                       TagSerialize |        Typeless_Span |    459.64 ns |    NA |   91.00 B |      0.0281 |           - |           - |               120 B |
|                       TagSerialize |            Utf8Json_ |    721.46 ns |    NA |  205.00 B |      0.0544 |           - |           - |               232 B |
|              TagSynonymDeserialize |            Hyperion_ |    764.07 ns |    NA |         - |      0.1087 |           - |           - |               456 B |
|              TagSynonymDeserialize | MessagePack_Official |    305.12 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |     MessagePack_Span |    340.67 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |          ProtobufNet |  1,947.55 ns |    NA |         - |      0.1221 |           - |           - |               512 B |
|              TagSynonymDeserialize |            SpanJson_ |    739.13 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |    Typeless_Official |    469.33 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |        Typeless_Span |    466.45 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|              TagSynonymDeserialize |            Utf8Json_ |  1,228.53 ns |    NA |         - |      0.0401 |           - |           - |               168 B |
|                TagSynonymSerialize |            Hyperion_ |    873.44 ns |    NA |  100.00 B |      0.1421 |           - |           - |               600 B |
|                TagSynonymSerialize | MessagePack_Official |    397.29 ns |    NA |   54.00 B |      0.0191 |           - |           - |                80 B |
|                TagSynonymSerialize |     MessagePack_Span |    402.52 ns |    NA |   54.00 B |      0.0191 |           - |           - |                80 B |
|                TagSynonymSerialize |          ProtobufNet |    854.33 ns |    NA |   42.00 B |      0.1507 |           - |           - |               632 B |
|                TagSynonymSerialize |            SpanJson_ |    555.81 ns |    NA |  178.00 B |      0.0486 |           - |           - |               208 B |
|                TagSynonymSerialize |    Typeless_Official |    551.23 ns |    NA |   98.00 B |      0.0296 |           - |           - |               128 B |
|                TagSynonymSerialize |        Typeless_Span |    483.82 ns |    NA |   98.00 B |      0.0296 |           - |           - |               128 B |
|                TagSynonymSerialize |            Utf8Json_ |    785.28 ns |    NA |  178.00 B |      0.0486 |           - |           - |               208 B |
|                 TagWikiDeserialize |            Hyperion_ |  3,164.40 ns |    NA |         - |      0.4005 |           - |           - |              1688 B |
|                 TagWikiDeserialize | MessagePack_Official |  1,334.69 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                 TagWikiDeserialize |     MessagePack_Span |  1,348.03 ns |    NA |         - |      0.1812 |           - |           - |               760 B |
|                 TagWikiDeserialize |          ProtobufNet |  4,519.57 ns |    NA |         - |      0.4425 |           - |           - |              1880 B |
|                 TagWikiDeserialize |            SpanJson_ |  2,559.80 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                 TagWikiDeserialize |    Typeless_Official |  1,484.83 ns |    NA |         - |      0.1793 |           - |           - |               760 B |
|                 TagWikiDeserialize |        Typeless_Span |  1,629.25 ns |    NA |         - |      0.1812 |           - |           - |               760 B |
|                 TagWikiDeserialize |            Utf8Json_ |  4,332.54 ns |    NA |         - |      0.1755 |           - |           - |               760 B |
|                   TagWikiSerialize |            Hyperion_ |  3,643.51 ns |    NA |  401.00 B |      0.4501 |           - |           - |              1896 B |
|                   TagWikiSerialize | MessagePack_Official |  1,265.36 ns |    NA |  178.00 B |      0.0477 |           - |           - |               208 B |
|                   TagWikiSerialize |     MessagePack_Span |  1,290.69 ns |    NA |  178.00 B |      0.0477 |           - |           - |               208 B |
|                   TagWikiSerialize |          ProtobufNet |  1,841.01 ns |    NA |  188.00 B |      0.1850 |           - |           - |               776 B |
|                   TagWikiSerialize |            SpanJson_ |  1,671.86 ns |    NA |  702.00 B |      0.1717 |           - |           - |               728 B |
|                   TagWikiSerialize |    Typeless_Official |  1,270.95 ns |    NA |  219.00 B |      0.0572 |           - |           - |               248 B |
|                   TagWikiSerialize |        Typeless_Span |  1,288.36 ns |    NA |  219.00 B |      0.0572 |           - |           - |               248 B |
|                   TagWikiSerialize |            Utf8Json_ |  2,151.84 ns |    NA |  702.00 B |      0.1717 |           - |           - |               728 B |
|                  TopTagDeserialize |            Hyperion_ |    749.94 ns |    NA |         - |      0.1068 |           - |           - |               448 B |
|                  TopTagDeserialize | MessagePack_Official |    265.39 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |     MessagePack_Span |    287.71 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |          ProtobufNet |  1,507.71 ns |    NA |         - |      0.1087 |           - |           - |               456 B |
|                  TopTagDeserialize |            SpanJson_ |    462.09 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |    Typeless_Official |    350.92 ns |    NA |         - |      0.0262 |           - |           - |               112 B |
|                  TopTagDeserialize |        Typeless_Span |    376.15 ns |    NA |         - |      0.0267 |           - |           - |               112 B |
|                  TopTagDeserialize |            Utf8Json_ |    767.03 ns |    NA |         - |      0.0257 |           - |           - |               112 B |
|                    TopTagSerialize |            Hyperion_ |    950.91 ns |    NA |   87.00 B |      0.1488 |           - |           - |               632 B |
|                    TopTagSerialize | MessagePack_Official |    307.95 ns |    NA |   35.00 B |      0.0148 |           - |           - |                64 B |
|                    TopTagSerialize |     MessagePack_Span |    248.03 ns |    NA |   35.00 B |      0.0148 |           - |           - |                64 B |
|                    TopTagSerialize |          ProtobufNet |    711.01 ns |    NA |   40.00 B |      0.1488 |           - |           - |               624 B |
|                    TopTagSerialize |            SpanJson_ |    364.97 ns |    NA |  149.00 B |      0.0415 |           - |           - |               176 B |
|                    TopTagSerialize |    Typeless_Official |    498.38 ns |    NA |   87.00 B |      0.0257 |           - |           - |               112 B |
|                    TopTagSerialize |        Typeless_Span |    317.92 ns |    NA |   87.00 B |      0.0267 |           - |           - |               112 B |
|                    TopTagSerialize |            Utf8Json_ |    394.23 ns |    NA |  149.00 B |      0.0415 |           - |           - |               176 B |
|                    UserDeserialize |            Hyperion_ |  2,960.84 ns |    NA |         - |      0.3891 |           - |           - |              1640 B |
|                    UserDeserialize | MessagePack_Official |  1,300.31 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|                    UserDeserialize |     MessagePack_Span |  1,396.01 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|                    UserDeserialize |          ProtobufNet |  4,064.18 ns |    NA |         - |      0.2823 |           - |           - |              1192 B |
|                    UserDeserialize |            SpanJson_ |  3,187.07 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|                    UserDeserialize |    Typeless_Official |  1,541.25 ns |    NA |         - |      0.1431 |           - |           - |               600 B |
|                    UserDeserialize |        Typeless_Span |  1,569.44 ns |    NA |         - |      0.1431 |           - |           - |               600 B |
|                    UserDeserialize |            Utf8Json_ |  4,965.77 ns |    NA |         - |      0.1373 |           - |           - |               600 B |
|                      UserSerialize |            Hyperion_ |  3,847.32 ns |    NA |  355.00 B |      0.4730 |           - |           - |              1992 B |
|                      UserSerialize | MessagePack_Official |  1,614.80 ns |    NA |  210.00 B |      0.0572 |           - |           - |               240 B |
|                      UserSerialize |     MessagePack_Span |  1,359.82 ns |    NA |  210.00 B |      0.0553 |           - |           - |               240 B |
|                      UserSerialize |          ProtobufNet |  1,834.28 ns |    NA |  215.00 B |      0.1926 |           - |           - |               808 B |
|                      UserSerialize |            SpanJson_ |  2,300.53 ns |    NA |  898.00 B |      0.2174 |           - |           - |               928 B |
|                      UserSerialize |    Typeless_Official |  1,466.34 ns |    NA |  236.00 B |      0.0610 |           - |           - |               264 B |
|                      UserSerialize |        Typeless_Span |  1,339.07 ns |    NA |  236.00 B |      0.0610 |           - |           - |               264 B |
|                      UserSerialize |            Utf8Json_ |  3,050.95 ns |    NA |  898.00 B |      0.2174 |           - |           - |               928 B |
|            UserTimelineDeserialize |            Hyperion_ |  1,698.92 ns |    NA |         - |      0.2193 |           - |           - |               920 B |
|            UserTimelineDeserialize | MessagePack_Official |    503.49 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |     MessagePack_Span |    516.62 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |          ProtobufNet |  2,133.32 ns |    NA |         - |      0.1411 |           - |           - |               600 B |
|            UserTimelineDeserialize |            SpanJson_ |  1,045.68 ns |    NA |         - |      0.0591 |           - |           - |               256 B |
|            UserTimelineDeserialize |    Typeless_Official |    645.57 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |        Typeless_Span |    627.29 ns |    NA |         - |      0.0601 |           - |           - |               256 B |
|            UserTimelineDeserialize |            Utf8Json_ |  1,799.04 ns |    NA |         - |      0.0591 |           - |           - |               256 B |
|              UserTimelineSerialize |            Hyperion_ |  1,825.58 ns |    NA |  241.00 B |      0.2270 |           - |           - |               960 B |
|              UserTimelineSerialize | MessagePack_Official |    601.85 ns |    NA |   70.00 B |      0.0219 |           - |           - |                96 B |
|              UserTimelineSerialize |     MessagePack_Span |    526.42 ns |    NA |   70.00 B |      0.0219 |           - |           - |                96 B |
|              UserTimelineSerialize |          ProtobufNet |    976.17 ns |    NA |   70.00 B |      0.1545 |           - |           - |               656 B |
|              UserTimelineSerialize |            SpanJson_ |    716.26 ns |    NA |  272.00 B |      0.0715 |           - |           - |               304 B |
|              UserTimelineSerialize |    Typeless_Official |    577.43 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|              UserTimelineSerialize |        Typeless_Span |    574.14 ns |    NA |  122.00 B |      0.0353 |           - |           - |               152 B |
|              UserTimelineSerialize |            Utf8Json_ |    962.67 ns |    NA |  272.00 B |      0.0706 |           - |           - |               304 B |
|         WritePermissionDeserialize |            Hyperion_ |    870.04 ns |    NA |         - |      0.1163 |           - |           - |               488 B |
|         WritePermissionDeserialize | MessagePack_Official |    269.22 ns |    NA |         - |      0.0281 |           - |           - |               120 B |
|         WritePermissionDeserialize |     MessagePack_Span |    286.26 ns |    NA |         - |      0.0281 |           - |           - |               120 B |
|         WritePermissionDeserialize |          ProtobufNet |  1,407.23 ns |    NA |         - |      0.1087 |           - |           - |               464 B |
|         WritePermissionDeserialize |            SpanJson_ |    503.46 ns |    NA |         - |      0.0277 |           - |           - |               120 B |
|         WritePermissionDeserialize |    Typeless_Official |    372.77 ns |    NA |         - |      0.0286 |           - |           - |               120 B |
|         WritePermissionDeserialize |        Typeless_Span |    387.70 ns |    NA |         - |      0.0286 |           - |           - |               120 B |
|         WritePermissionDeserialize |            Utf8Json_ |    852.22 ns |    NA |         - |      0.0277 |           - |           - |               120 B |
|           WritePermissionSerialize |            Hyperion_ |  1,314.42 ns |    NA |   92.00 B |      0.1564 |           - |           - |               664 B |
|           WritePermissionSerialize | MessagePack_Official |    350.45 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|           WritePermissionSerialize |     MessagePack_Span |    267.97 ns |    NA |   28.00 B |      0.0129 |           - |           - |                56 B |
|           WritePermissionSerialize |          ProtobufNet |    818.21 ns |    NA |   34.00 B |      0.1488 |           - |           - |               624 B |
|           WritePermissionSerialize |            SpanJson_ |    334.74 ns |    NA |  169.00 B |      0.0472 |           - |           - |               200 B |
|           WritePermissionSerialize |    Typeless_Official |    343.58 ns |    NA |   89.00 B |      0.0281 |           - |           - |               120 B |
|           WritePermissionSerialize |        Typeless_Span |    327.73 ns |    NA |   89.00 B |      0.0286 |           - |           - |               120 B |
|           WritePermissionSerialize |            Utf8Json_ |    379.14 ns |    NA |  169.00 B |      0.0453 |           - |           - |               192 B |
