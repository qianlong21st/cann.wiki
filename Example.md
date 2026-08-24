# 1 固定长度的加法算子
https://gitee.com/ascend/samples/blob/master/operator/ascendc/0_introduction/3_add_kernellaunch/AddKernelInvocationAcl/add_custom.cpp

# 2 Tiling可变加法算子，但是Tiling结构体需要自己分配

https://gitee.com/ascend/samples/blob/master/operator/ascendc/0_introduction/3_add_kernellaunch/AddKernelInvocationTilingNeo/main.cpp

# 3 注册host/npu侧算子，并通过aclnnAddCustom来执行（Tiling结构体无需自己分配）
https://gitee.com/ascend/samples/tree/master/operator/ascendc/0_introduction/2_add_frameworklaunchlite

# 4. 非对齐的Tiling函数如何写
https://gitee.com/ascend/samples/blob/master/operator/ascendc/0_introduction/15_sub_frameworklaunch/SubCustom/op_host/sub_custom.cpp

# 5. 生成算子工程
算子原型定义json文件
```json
[
    {
        "op": "AddCustom",
        "input_desc": [
            {
                "name": "x",
                "param_type": "required",
                "format": [
                    "ND"
                ],
                "type": [
                    "float16"
                ]
            },
            {
                "name": "y",
                "param_type": "required",
                "format": [
                    "ND"
                ],
                "type": [
                    "float16"
                ]
            }
        ],
        "output_desc": [
            {
                "name": "z",
                "param_type": "required",
                "format": [
                    "ND"
                ],
                "type": [
                    "float16"
                ]
            }
        ]
    }
]
```
执行生成命令
```
msopgen gen -i AddCustom.json -c ai_core-ascend910 -lan cpp -out AddCustom
msopgen gen -i AddCustom.json -c ai_core-ascend910 -lan py -out AddCustomPy
```


