# 开发镜像准备
```
#!/bin/bash
# 文件名: start.sh
# 用法:
#   ./start.sh              # 启动/确保容器运行
#   ./start.sh exec <cmd>   # 在容器中执行命令（自动加载环境）
#   ./start.sh shell        # 进入容器交互式shell

CONTAINER_NAME="ascend_dev4"
IMAGE_NAME="ascendai/cann:9.0.0-910-openeuler24.03-py3.11-devel"
WORK_DIR="/home/qianlong"

# 容器内环境初始化脚本（供 docker exec source 使用）
INIT_SCRIPT="/tmp/cann_env.sh"

create_init_script() {
cat > /tmp/cann_env.sh << 'ENVEOF'
#!/bin/bash
# 加载用户 profile
[ -f /home/qianlong/.profile ] && source /home/qianlong/.profile
[ -f /home/qianlong/.bashrc ] && source /home/qianlong/.bashrc

# 加载 CANN 环境
if [ -f /usr/local/Ascend/ascend-toolkit/latest/set_env.sh ]; then
    source /usr/local/Ascend/ascend-toolkit/latest/set_env.sh
elif [ -f /usr/local/Ascend/ascend-toolkit/set_env.sh ]; then
    source /usr/local/Ascend/ascend-toolkit/set_env.sh
fi

# 加载 profile.d
for script in /etc/profile.d/*.sh; do
    [ -f "$script" ] && source "$script" 2>/dev/null
done

# git 安全目录
git config --global --add safe.directory /home/qianlong/workspace/cann/runtime 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/hccl 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/ops-transformer 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/hcomm 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/ops-collections 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/ops-nn 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/ops-tensor 2>/dev/null

# 代理
if [ -n "$http_proxy" ]; then
    git config --global http.proxy "$http_proxy"
    git config --global https.proxy "$https_proxy"
fi
ENVEOF
chmod +x /tmp/cann_env.sh
}

ensure_running() {
    if docker ps --format '{{.Names}}' | grep -q "^${CONTAINER_NAME}$"; then
        return 0
    elif docker ps -a --format '{{.Names}}' | grep -q "^${CONTAINER_NAME}$"; then
        echo "启动已停止的容器 ${CONTAINER_NAME}..."
        docker start ${CONTAINER_NAME} >/dev/null
    else
        echo "创建并启动容器 ${CONTAINER_NAME}..."
        docker run -d \
            --name ${CONTAINER_NAME} \
            --device=/dev/davinci0 \
            --device=/dev/davinci1 \
            --device=/dev/davinci2 \
            --device=/dev/davinci3 \
            --device=/dev/davinci4 \
            --device=/dev/davinci5 \
            --device=/dev/davinci6 \
            --device=/dev/davinci7 \
            --device=/dev/davinci_manager \
            --device=/dev/devmm_svm \
            --device=/dev/hisi_hdc \
            -v /usr/local/dcmi:/usr/local/dcmi \
            -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi \
            -v /usr/local/Ascend/driver/lib64/:/usr/local/Ascend/driver/lib64/ \
            -v ${WORK_DIR}:${WORK_DIR} \
            -v /tmp/cann_env.sh:/tmp/cann_env.sh \
            -e http_proxy=${http_proxy} \
            -e https_proxy=${https_proxy} \
            -e no_proxy=${no_proxy} \
            -e HTTP_PROXY=${HTTP_PROXY} \
            -e HTTPS_PROXY=${HTTPS_PROXY} \
            -e NO_PROXY=${NO_PROXY} \
            -w ${WORK_DIR}/workspace/cann \
            ${IMAGE_NAME} \
            tail -f /dev/null
    fi
    # 确保容器内也有 env 脚本（容器可能已存在但没挂载）
    docker cp /tmp/cann_env.sh ${CONTAINER_NAME}:/tmp/cann_env.sh 2>/dev/null
}

# 在容器中执行命令（先 source 环境脚本）
exec_in_container() {
    docker exec ${CONTAINER_NAME} bash -c "source /tmp/cann_env.sh && cd /home/qianlong/workspace/cann/runtime && $*"
}

# 入口
create_init_script
ensure_running

case "${1:-}" in
    exec)
        shift
        exec_in_container "$@"
        ;;
    shell)
        docker exec -it ${CONTAINER_NAME} bash -c "source /tmp/cann_env.sh && cd /home/qianlong/workspace/cann && exec /bin/bash"
        ;;
    *)
        echo "容器 ${CONTAINER_NAME} 已就绪 (running)"
        echo "用法: $0 exec <cmd>  - 在容器中执行命令"
        echo "      $0 shell       - 进入容器交互式shell"
        ;;
esac
```
# Hello World
1. hello_world.cpp
```
#include "kernel_operator.h"

extern "C" __global__ __aicore__ void hello_world()
{
    AscendC::printf("Hello World!!!\n");
}

void hello_world_do(uint32_t blockDim, void *stream)
{
    hello_world<<<blockDim, nullptr, stream>>>();
}
```
2. main.cpp
```
#include "acl/acl.h"
extern void hello_world_do(uint32_t coreDim, void *stream);

int32_t main(int argc, char const *argv[])
{
    aclInit(nullptr);
    int32_t deviceId = 0;
    aclrtSetDevice(deviceId);
    aclrtStream stream = nullptr;
    aclrtCreateStream(&stream);
    
    // 8 indicates the kernel function will be executed on eight cores.
    constexpr uint32_t blockDim = 8;
    hello_world_do(blockDim, stream);
    aclrtSynchronizeStream(stream);

    aclrtDestroyStream(stream);
    aclrtResetDevice(deviceId);
    aclFinalize();
    return 0;
}
```
# 如何编译
```
#!/bin/bash
install_path=/usr/local/Ascend/cann-9.0.0
source $install_path/bin/setenv.bash

ALL_INCLUDE_DIRS=$(find ${install_path}/x86_64-linux/asc ${install_path}/x86_64-linux/ascendc -type d 2>/dev/null | sort | sed 's/^/-I/g' | tr '\n' ' ')

ccec -xcce hello_world.cpp \
     --cce-aicore-arch=dav-c100 \
     ${ALL_INCLUDE_DIRS} \
     -L${install_path}/x86_64-linux/lib64 \
     -lruntime -lascendcl -lstdc++ -O2 -std=c++17 \
     -shared -fPIC \
     -o libhello_world_npu.so

install_path=/usr/local/Ascend/cann-9.0.0
source $install_path/bin/setenv.bash

g++ main.cpp \
    -I${install_path}/x86_64-linux/include \
    -I${install_path}/x86_64-linux/asc/include \
    -I${install_path}/x86_64-linux/ascendc/include \
    -L${install_path}/x86_64-linux/lib64 \
    -L. \
    -lruntime -lascendcl -lstdc++ -lhello_world_npu \
    -O2 -std=c++17 \
    -o main_host
```
# 如何通过cmake进行编译
```
cmake_minimum_required(VERSION 3.10)
project(HelloWorldNPU)

# 设置 C++ 标准
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 设置 CANN 安装路径
set(CANN_INSTALL_PATH "/usr/local/Ascend/cann-9.0.0" CACHE PATH "CANN installation path")
set(NPU_ARCH "dav-c100" CACHE STRING "NPU architecture")

# ============================================
# 1. 编译 NPU 算子（动态库）
# ============================================
# 手动构建必要的头文件路径（减少 find 的负担，同时确保关键路径被包含）
set(ASC_INCLUDE_FLAGS 
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc/include"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc/include/basic_api"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc/include/interface"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc/include/impl"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc/include/kernel"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc/impl"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/asc/impl/basic_api"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/ascendc/include"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/ascendc/include/basic_api"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/ascendc/include/impl"
    "-I${CANN_INSTALL_PATH}/x86_64-linux/include"
)

# 添加自定义命令编译 NPU 算子
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/libhello_world_npu.so
    COMMAND ccec -xcce ${CMAKE_CURRENT_SOURCE_DIR}/hello_world.cpp
        --cce-aicore-arch=${NPU_ARCH}
        ${ASC_INCLUDE_FLAGS}
        -L${CANN_INSTALL_PATH}/x86_64-linux/lib64
        -lruntime -lascendcl -lstdc++
        -O2 -std=c++17
        -shared -fPIC
        -o ${CMAKE_CURRENT_BINARY_DIR}/libhello_world_npu.so
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/hello_world.cpp
    COMMENT "Building NPU kernel library"
)

# 创建自定义目标
add_custom_target(npu_kernel ALL
    DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/libhello_world_npu.so
)

# ============================================
# 2. 编译 Host 端程序
# ============================================
set(CANN_LIB_DIR ${CANN_INSTALL_PATH}/x86_64-linux/lib64)

add_executable(main_host main.cpp)

target_include_directories(main_host PRIVATE
    ${CANN_INSTALL_PATH}/x86_64-linux/include
    ${CANN_INSTALL_PATH}/x86_64-linux/asc/include
    ${CANN_INSTALL_PATH}/x86_64-linux/ascendc/include
)

target_link_directories(main_host PRIVATE
    ${CANN_LIB_DIR}
    ${CMAKE_CURRENT_BINARY_DIR}
)

target_link_libraries(main_host
    runtime
    ascendcl
    stdc++
    hello_world_npu
)

set_target_properties(main_host PROPERTIES
    BUILD_RPATH "${CANN_LIB_DIR}:${CMAKE_CURRENT_BINARY_DIR}"
    INSTALL_RPATH "${CANN_LIB_DIR}:${CMAKE_CURRENT_BINARY_DIR}"
)

add_dependencies(main_host npu_kernel)

# ============================================
# 3. 辅助目标
# ============================================
add_custom_target(run
    COMMAND ${CMAKE_CURRENT_BINARY_DIR}/main_host
    DEPENDS main_host
    COMMENT "Running main_host"
)

add_custom_target(clean_all
    COMMAND ${CMAKE_COMMAND} -E remove 
        ${CMAKE_CURRENT_BINARY_DIR}/libhello_world_npu.so
        ${CMAKE_CURRENT_BINARY_DIR}/main_host
    COMMENT "Cleaning built files"
)
```
