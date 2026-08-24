1. pytorch支持通过插件形式实现不同平台下的算子
2. https://github.com/Ascend/pytorch.git 中实现了pytroch在npu下的算子
3. 自定义算子形式如下：
* yaml中指定算子名称
samples/operator/ascendc/tutorials/AddCustomSample/FrameworkLaunch/PytorchInvocation/op_plugin_patch/op_plugin_functions.yaml
```
  - func: npu_add_custom(Tensor x, Tensor y) -> Tensor
    op_api: all_version
```
* 通过torch npu中封装的EXEC_NPU_CMD接口来调用对应的ascend算子
samples/operator/ascendc/tutorials/AddCustomSample/FrameworkLaunch/PytorchInvocation/op_plugin_patch/AddCustomKernelNpuApi.cpp
```
#include "op_plugin/AclOpsInterface.h"
#include "op_plugin/OpApiInterface.h"
#include "op_plugin/utils/op_api_common.h"

namespace op_api {
using npu_preparation = at_npu::native::OpPreparation;

at::Tensor npu_add_custom(const at::Tensor &x, const at::Tensor &y)
{
    at::Tensor result = npu_preparation::apply_tensor_without_format(x); // Create output memory

    // calculate the output result of the NPU
    EXEC_NPU_CMD(aclnnAddCustom, x, y, result);
    return result;
}
} // namespace op_api
```
* 用例调用如下：
```
import torch
import torch_npu
from torch_npu.testing.testcase import TestCase, run_tests

torch.npu.config.allow_internal_format = False


class TestCustomAdd(TestCase):

    def test_add_custom(self):
        length = [8, 2048]
        x = torch.rand(length, device='cpu', dtype=torch.float16)
        y = torch.rand(length, device='cpu', dtype=torch.float16)
        print(x, '\n', y)

        torch.npu.synchronize()
        output = torch_npu.npu_add_custom(x.npu(), y.npu()).cpu()
        torch.npu.synchronize()

        print(output)
        self.assertRtolEqual(output, x + y)


if __name__ == "__main__":
    run_tests()
```