test version: v5.2.0  \\
增加测试基准：  (INT_TYPE)((double) num / (double)div)   命名为 system_f \\
原始代码中 system标签测试基准为  num / div  \\
algo 生成的函数方式（0/1/2）： "[STYLE] in [MACRO, TEMPLATE, CONST_FUNC]"  \\
#结论(unit: ns)
dividor生成用时 1000~1390  \\
1. double优化节省50%时间 \\
2. 由于有算子生成时间，对于编译期确定的分母，libdivde始终有优势；对于运行时分母，叠加算子生成时间，int64的除法使用libdivide才有优势；否则直接使用浮点数除法更快
详细结果\\
                   === libdivide u16 benchmark ===
     #     system   system_f     scalar     scl_bf     vector     vec_bf      gener   algo
     2   2231.598   1115.799    392.914    988.007     55.313     68.665   1392.365    0
     3   2231.598   1115.799    661.850    986.099     57.220     68.665   1392.365    1
     7   2231.598   1115.799    986.099    986.099     76.294     70.572   1392.365    2

                   === libdivide s32 benchmark ===
     #     system   system_f     scalar     scl_bf     vector     vec_bf      gener   algo
     2   2231.055   1119.335    820.465   1140.275    146.580    232.243   1113.624    0
     5   2231.055   1119.335    807.139   1142.178    184.652    232.243   1113.624    1
     3   2231.055   1119.335   1020.346   1138.371    213.207    226.532   1113.624    2

                  === libdivide u32 benchmark ===
     #     system   system_f     scalar     scl_bf     vector     vec_bf      gener   algo
     2   2230.514   1119.057    404.684    883.466     93.096    188.093   1113.357    0
     3   2230.514   1119.057    666.874    883.466    161.494    188.093   1113.357    1
     7   2230.514   1119.057    883.466    883.466    191.893    188.093   1113.357    2

                  === libdivide u64 benchmark ===
     #     system   system_f     scalar     scl_bf     vector     vec_bf      gener   algo
     2   7024.765   4478.455    432.968    909.805    181.198    543.594   1111.984    0
     3   7024.765   4476.547    694.275    909.805    478.745    553.131   1111.984    1
     7   7024.765   4478.455    909.805    909.805    560.760    555.038   1113.892    2