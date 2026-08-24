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

msopgen gen -i AddCustom.json -c ai_core-Ascend910B2 -lan cpp -out AddCustom

```
修改AddCustom/CMakePresets.json中算子的安装路径：
```
                "ASCEND_CANN_PACKAGE_PATH": {
                    "type": "PATH",
                    "value": "/usr/local/Ascend/cann-9.0.0"
                },
```
如上ASCEND_CANN_PACKAGE_PATH指定的是默认的Ascend的安装路径，可以按需修改。

* 部署算子包：
 - 直接执行./xxx.run包， <ASCEND_CANN_PACKAGE_PATH>/opp/vendors目录下
 - 执行 ./xxx.run --install-path=xxx，则将算子安装到指定目录下，此时需要将自定义安装目录添加到ASCEND_CUSTOM_OPP_PATH变量才能使得算子在当前环境生效

# 6. 算子调用
* 离线调用
* 在线调用
* - 编译并运行
* - 先编译，后单独运行
https://gitee.com/ascend/samples/tree/master/operator/ascendc/0_introduction/1_add_frameworklaunch/AclOnlineModel

注意：https://gitee.com/ascend/samples/tree/master/operator/ascendc/tutorials/AddCustomSample/FrameworkLaunch/AclOfflineModel中的样例是可以完整编译atc离线模型并且进行执行的。

## 6.1 AclNNInvocation
https://gitee.com/ascend/samples/tree/master/operator/ascendc/0_introduction/1_add_frameworklaunch/AclNNInvocation
重点CMake中如何设置include和lib为：
```
set(INC_PATH "/usr/local/Ascend/ascend-toolkit/latest")
set(CUST_PKG_PATH "${INC_PATH}/opp/vendors/customize/op_api")

include_directories(
    ../inc       # 本目录下的头文件
    ${INC_PATH}/include   # /usr/local/Ascend/ascend-toolkit/latest/include
    ${CUST_PKG_PATH}/include   # /usr/local/Ascend/ascend-toolkit/latest/opp/vendors/customize/op_api
)

set(LIB_PATH "/usr/local/Ascend/ascend-toolkit/latest/${CMAKE_SYSTEM_PROCESSOR}-${SYSTEM_NAME_LOWER}/lib64")
link_directories(
    ${LIB_PATH}   # /usr/local/Ascend/ascend-toolkit/latest/x86_64-linux/lib64
    ${CUST_PKG_PATH}/lib # /usr/local/Ascend/ascend-toolkit/latest/opp/vendors/customize/lib
)


target_link_libraries(execute_add_op
    ascendcl
    cust_opapi
    acl_op_compiler
    nnopbase
    stdc++
)
```
执行时主要通过aclnnAddCustomGetWorkspaceSize和aclnnAddCustom来调用并执行算子， 注意aclnnAddCustom算子执行时并没有设置调用多少核，实际上其内部进行了封装，它会去读取并执行 Tiling 阶段已经制定好的“多核并行计划”。
```
bool OpRunner::RunOp()
{
    for (size_t i = 0; i < numInputs_; ++i) {
        auto size = GetInputSize(i);
        aclrtMemcpyKind kind = ACL_MEMCPY_HOST_TO_DEVICE;
        if (g_isDevice) {
            kind = ACL_MEMCPY_DEVICE_TO_DEVICE;
        }
        if (aclrtMemcpy(devInputs_[i], size, hostInputs_[i], size, kind) != ACL_SUCCESS) {
            ERROR_LOG("Copy input[%zu] failed", i);
            return false;
        }
        INFO_LOG("Copy input[%zu] success", i);
    }

    aclrtStream stream = nullptr;
    if (aclrtCreateStream(&stream) != ACL_SUCCESS) {
        ERROR_LOG("Create stream failed");
        return false;
    }
    INFO_LOG("Create stream success");

    size_t workspaceSize = 0;
    aclOpExecutor *handle = nullptr;
    auto ret =
        aclnnAddCustomGetWorkspaceSize(inputTensor_[0], inputTensor_[1], outputTensor_[0], &workspaceSize, &handle);
    if (ret != ACL_SUCCESS) {
        (void)aclrtDestroyStream(stream);
        ERROR_LOG("Get Operator Workspace failed. error code is %d", static_cast<int32_t>(ret));
        return false;
    }
    INFO_LOG("Execute aclnnAddCustomGetWorkspaceSize success, workspace size %lu", workspaceSize);

    if (workspaceSize != 0) {
        if (aclrtMalloc(&workspace_, workspaceSize, ACL_MEM_MALLOC_HUGE_FIRST) != ACL_SUCCESS) {
            ERROR_LOG("Malloc device memory failed");
        }
    }

    ret = aclnnAddCustom(workspace_, workspaceSize, handle, stream);
    if (ret != ACL_SUCCESS) {
        (void)aclrtDestroyStream(stream);
        ERROR_LOG("Execute Operator failed. error code is %d", static_cast<int32_t>(ret));
        return false;
    }
    INFO_LOG("Execute aclnnAddCustom success");

    // The unit of 5000 is ms.
    ret = aclrtSynchronizeStreamWithTimeout(stream, 5000);
    if (ret != SUCCESS) {
        ERROR_LOG("Synchronize stream failed. error code is %d", static_cast<int32_t>(ret));
        (void)aclrtDestroyStream(stream);
        return false;
    }
    INFO_LOG("Synchronize stream success");

    for (size_t i = 0; i < numOutputs_; ++i) {
        auto size = GetOutputSize(i);
        aclrtMemcpyKind kind = ACL_MEMCPY_DEVICE_TO_HOST;
        if (g_isDevice) {
            kind = ACL_MEMCPY_DEVICE_TO_DEVICE;
        }
        if (aclrtMemcpy(hostOutputs_[i], size, devOutputs_[i], size, kind) != ACL_SUCCESS) {
            INFO_LOG("Copy output[%zu] success", i);
            (void)aclrtDestroyStream(stream);
            return false;
        }
        INFO_LOG("Copy output[%zu] success", i);
    }

    (void)aclrtDestroyStream(stream);
    return true;
}
```
## 6.2 Offline 模式(aclopExecuteV2)
使用atc工具事先将算子编译到op_models目录下，之后调用aclopSetModelDir设置路径
atc工具编译时还分dynamic、static模式

注意已下载的开发镜像中缺少python依赖，需要额外安装如下依赖：
```
  pip install decorator
  pip install sympy
  pip install scipy
```

*  atc --singleop=scripts/add_custom_dynamic_shape.json --output=op_models/ --soc_version=Ascend910A
add_custom_dynamic_shape.json
```
[
    {
        "op": "AddCustom",
        "input_desc": [
            {
                "name": "x",
                "param_type": "required",
                "format": "ND",
                "shape": [-1, -1],
                "shape_range": [[1,-1],[1,-1]],
                "type": "float16"
            },
            {
                "name": "y",
                "param_type": "required",
                "format":"ND",
                "shape": [-1, -1],
                "shape_range": [[1,-1],[1,-1]],
                "type": "float16"
            }
        ],
        "output_desc": [
            {
                "name": "z",
                "param_type": "required",
                "format":  "ND",
                "shape": [-1, -1],
                "shape_range": [[1,-1],[1,-1]],
                "type": "float16"
            }
        ]
    }
]

```

*  atc --singleop=scripts/add_custom_static_shape.json --output=op_models/ --soc_version=Ascend910A
```
[
    {
        "op": "AddCustom",
        "input_desc": [
            {
                "name": "x",
                "param_type": "required",
                "format": "ND",
                "shape": [8, 2048],
                "type": "float16"
            },
            {
                "name": "y",
                "param_type": "required",
                "format":"ND",
                "shape": [8, 2048],
                "type": "float16"
            }
        ],
        "output_desc": [
            {
                "name": "z",
                "param_type": "required",
                "format":  "ND",
                "shape": [8, 2048],
                "type": "float16"
            }
        ]
    }
]
```


```
    // set model path
    if (aclopSetModelDir("../op_models") != ACL_SUCCESS) {
        std::cerr << "Load single op model failed" << std::endl;
        (void)aclFinalize();
        return FAILED;
    }
```
最后执行的时候使用aclopExecuteV2接口直接调用算子
```
bool OpRunner::RunOp()
{
    for (size_t i = 0; i < numInputs_; ++i) {
        auto size = GetInputSize(i);
        aclrtMemcpyKind kind = ACL_MEMCPY_HOST_TO_DEVICE;
        if (g_isDevice) {
            kind = ACL_MEMCPY_DEVICE_TO_DEVICE;
        }
        if (aclrtMemcpy(devInputs_[i], size, hostInputs_[i], size, kind) != ACL_SUCCESS) {
            ERROR_LOG("Copy input[%zu] failed", i);
            return false;
        }
        INFO_LOG("Copy input[%zu] success", i);
    }

    aclrtStream stream = nullptr;
    if (aclrtCreateStream(&stream) != ACL_SUCCESS) {
        ERROR_LOG("Create stream failed");
        return false;
    }
    INFO_LOG("Create stream success");

    auto ret = aclopExecuteV2(opDesc_->opType.c_str(), numInputs_, opDesc_->inputDesc.data(), inputBuffers_.data(),
                              numOutputs_, opDesc_->outputDesc.data(), outputBuffers_.data(), opDesc_->opAttr, stream);
    if (ret == ACL_ERROR_OP_TYPE_NOT_MATCH || ret == ACL_ERROR_OP_INPUT_NOT_MATCH ||
        ret == ACL_ERROR_OP_OUTPUT_NOT_MATCH || ret == ACL_ERROR_OP_ATTR_NOT_MATCH) {
        ERROR_LOG("[%s] op with the given description is not compiled. Please run atc first, errorCode is %d",
                  opDesc_->opType.c_str(), static_cast<int32_t>(ret));
        (void)aclrtDestroyStream(stream);
        return false;
    } else if (ret != ACL_SUCCESS) {
        (void)aclrtDestroyStream(stream);
        ERROR_LOG("Execute %s failed. errorCode is %d", opDesc_->opType.c_str(), static_cast<int32_t>(ret));
        return false;
    }
    INFO_LOG("Execute %s success", opDesc_->opType.c_str());

    if (aclrtSynchronizeStream(stream) != ACL_SUCCESS) {
        ERROR_LOG("Synchronize stream failed");
        (void)aclrtDestroyStream(stream);
        return false;
    }
    INFO_LOG("Synchronize stream success");

    for (size_t i = 0; i < numOutputs_; ++i) {
        auto size = GetOutputSize(i);
        aclrtMemcpyKind kind = ACL_MEMCPY_DEVICE_TO_HOST;
        if (g_isDevice) {
            kind = ACL_MEMCPY_DEVICE_TO_DEVICE;
        }
        if (aclrtMemcpy(hostOutputs_[i], size, devOutputs_[i], size, kind) != ACL_SUCCESS) {
            INFO_LOG("Copy output[%zu] success", i);
            (void)aclrtDestroyStream(stream);
            return false;
        }
        INFO_LOG("Copy output[%zu] success", i);
    }

    (void)aclrtDestroyStream(stream);
    return true;
}
```
## 6.3 Online模式(aclopCompileAndExecuteV2)
```
bool OpRunner::RunOp()
{
    for (size_t i = 0; i < numInputs_; ++i) {
        auto size = GetInputSize(i);
        aclrtMemcpyKind kind = ACL_MEMCPY_HOST_TO_DEVICE;
        if (g_isDevice) {
            kind = ACL_MEMCPY_DEVICE_TO_DEVICE;
        }
        if (aclrtMemcpy(devInputs_[i], size, hostInputs_[i], size, kind) != ACL_SUCCESS) {
            ERROR_LOG("Copy input[%zu] failed", i);
            return false;
        }
        INFO_LOG("Copy input[%zu] success", i);
    }

    aclrtStream stream = nullptr;
    if (aclrtCreateStream(&stream) != ACL_SUCCESS) {
        ERROR_LOG("Create stream failed");
        return false;
    }
    INFO_LOG("Create stream success");

    aclOpExecutor *handle = nullptr;

    auto ret =
        aclopCompileAndExecuteV2(opDesc_->opType.c_str(), numInputs_, opDesc_->inputDesc.data(), inputBuffers_.data(),
                                 numOutputs_, opDesc_->outputDesc.data(), outputBuffers_.data(), opDesc_->opAttr,
                                 ACL_ENGINE_SYS, ACL_COMPILE_SYS, nullptr, stream);
    if (ret != ACL_SUCCESS) {
        (void)aclrtDestroyStream(stream);
        ERROR_LOG("aclopCompileAndExecuteV2 Operator failed. error code is %d", static_cast<int32_t>(ret));
        return false;
    }
    ret = aclrtSynchronizeStreamWithTimeout(stream, 5000);
    if (ret != SUCCESS) {
        ERROR_LOG("Synchronize stream failed. error code is %d", static_cast<int32_t>(ret));
        (void)aclrtDestroyStream(stream);
        return false;
    }
    INFO_LOG("Synchronize stream success");

    for (size_t i = 0; i < numOutputs_; ++i) {
        auto size = GetOutputSize(i);
        aclrtMemcpyKind kind = ACL_MEMCPY_DEVICE_TO_HOST;
        if (g_isDevice) {
            kind = ACL_MEMCPY_DEVICE_TO_DEVICE;
        }
        if (aclrtMemcpy(hostOutputs_[i], size, devOutputs_[i], size, kind) != ACL_SUCCESS) {
            INFO_LOG("Copy output[%zu] success", i);
            (void)aclrtDestroyStream(stream);
            return false;
        }
        INFO_LOG("Copy output[%zu] success", i);
    }

    (void)aclrtDestroyStream(stream);
    return true;
}
```








