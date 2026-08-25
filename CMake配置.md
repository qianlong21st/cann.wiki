要将你的远程 Docker 容器配置到 VS Code 开发环境中，核心思路是：**通过 SSH 连接到远程服务器，然后使用 VS Code 的“附加到运行中的容器”功能，将开发环境无缝切换到容器内部**。下面我给出详细的步骤。

---

## ✅ 前提条件

*   本地已安装 VS Code。
*   远程服务器（`8.92.7.195`）已启动你的容器（执行 `./start.sh` 已确保容器 `ascend_dev_910b` 正在运行）。
*   远程服务器上已安装 Docker，且你的用户 `qianlong` 有权限操作 Docker（若需 `sudo`，请在后续命令中加上）。

---

## 📦 第一步：在本地 VS Code 中安装必要插件

在 VS Code 的扩展商店（`Ctrl+Shift+X`）中搜索并安装以下插件（**务必安装在本地**，远程连接时会自动同步到远程主机和容器）：

| 插件名称 | 插件 ID | 用途 |
| :--- | :--- | :--- |
| **Remote - SSH** | `ms-vscode-remote.remote-ssh` | 连接远程服务器 |
| **Remote - Containers** | `ms-vscode-remote.remote-containers` | 附加到运行中的容器 |
| **CMake Tools** | `ms-vscode.cmake-tools` | CMake 项目配置与构建 |
| **C/C++ Extension Pack** | `ms-vscode.cpptools-extension-pack` | C/C++ 智能感知、调试 |

> 注意：当 VS Code 连接到容器后，这些插件会被**自动安装到容器内部**，你只需在本地安装一次。

---

## 🔌 第二步：通过 SSH 连接到远程服务器

1. 在 VS Code 中按下 `F1`（或 `Ctrl+Shift+P`）打开命令面板。
2. 输入并选择 **`Remote-SSH: Connect to Host...`**。
3. 输入 `qianlong@8.92.7.195`，按回车。
4. 如果第一次连接，VS Code 会提示选择 SSH 配置文件（通常默认即可）。
5. 根据提示输入密码（或配置好 SSH 密钥免密登录）。
6. 连接成功后，VS Code 左下角会显示 **“SSH: 8.92.7.195”**，表示当前窗口已远程连接到服务器。

---

## 🐳 第三步：附加到运行中的容器

1. 在已连接到远程服务器的 VS Code 窗口中，再次按下 `F1`。
2. 输入并选择 **`Remote-Containers: Attach to Running Container...`**。
3. VS Code 会列出远程服务器上所有正在运行的容器，从中选择 **`ascend_dev_910b`**。
4. 等待片刻，VS Code 会重新加载窗口，左下角将显示 **“Dev Container: ascend_dev_910b”**，表示你现在的工作环境已经位于容器内部。

---

## 📂 第四步：打开工作目录

在容器内，你需要打开挂载的代码目录（即宿主机上的 `/home/qianlong`，容器内也映射为 `/home/qianlong`）。

- 在 VS Code 中，点击 **“文件” → “打开文件夹”**，路径输入 `/home/qianlong`（或具体到 `/home/qianlong/workspace/cann`）。
- 确认后，VS Code 会将此目录作为工作区，所有后续操作（终端、编译、调试）都将在容器内进行。

---

## ⚙️ 第五步：配置 CMake 和编译环境

### 1. 确保容器内有 CMake 和 GCC
进入容器终端（`Ctrl+`` ` 打开终端），检查：
```bash
cmake --version
gcc --version
g++ --version
```
如果缺失，安装（以 Ubuntu 为例）：
```bash
sudo apt update
sudo apt install -y cmake g++ build-essential
```

### 2. 配置 CMake Tools 插件
由于容器内用户 `qianlong` 与宿主机 UID 一致，文件权限正常。CMake Tools 会自动检测编译器。

- 在 VS Code 中按下 `Ctrl+Shift+P`，输入 **`CMake: Select a Kit`**，选择已检测到的编译器（如 `GCC 11.4.0`）。
- 如果列表为空，可以手动指定：在 `.vscode/settings.json` 中设置（没有则创建）：
  ```json
  {
      "cmake.cmakePath": "/usr/bin/cmake",
      "cmake.buildDirectory": "${workspaceFolder}/build",
      "cmake.generator": "Unix Makefiles"
  }
  ```

### 3. 配置代码跳转（IntelliSense）
CMake Tools 默认会生成 `compile_commands.json` 并自动提供给 C/C++ 插件使用。若跳转仍不正常：

- 确保 `CMakeLists.txt` 中正确设置了包含目录（如 `target_include_directories`）。
- 必要时，可在 `.vscode/c_cpp_properties.json` 中手动指定头文件路径（但一般不推荐，优先让 CMake 自动推导）。

### 4. 构建与调试
- 在底部状态栏，点击 “Build” 按钮（或按 `F7`）即可构建项目。
- 配置调试任务：创建 `.vscode/launch.json`，使用 CMake Tools 提供的动态变量 `"${command:cmake.launchTargetPath}"` 作为 `program` 字段，这样就能调试当前选中的目标。

---

## 🧪 验证环境

打开一个 C/C++ 源文件，尝试：
- 鼠标悬停看类型提示；
- `Ctrl+点击` 跳转到定义；
- 在终端中执行 `npu-smi info`（确认 NPU 设备正常）。

如果一切正常，说明 VS Code 已完美集成到容器内。

---

## 💡 附加说明

*   **插件自动安装**：当你附加到容器时，VS Code 会自动将本地已安装的远程相关插件（如 CMake Tools）安装到容器中，无需手动操作。
*   **保存 SSH 配置**：为避免每次输入密码，可将本地公钥复制到远程服务器的 `~/.ssh/authorized_keys` 中。
*   **如果容器内没有 `sudo` 权限**：你的脚本中容器内用户 `qianlong` 没有 sudo 权限，但安装软件包需要 root。可以在 `start.sh` 中创建用户时加入 `wheel` 组或直接使用 `docker exec -u root` 临时安装，或者在你附加容器后，用 `docker exec -it -u root ascend_dev_910b bash` 进入 root 终端安装所需工具。

---

## 📝 总结命令（快速回顾）

```bash
# 本地 VS Code 中（打开命令面板 F1）
1. Remote-SSH: Connect to Host...  -> qianlong@8.92.7.195
2. Remote-Containers: Attach to Running Container... -> ascend_dev_910b
3. 打开文件夹 -> /home/qianlong
4. 安装容器内缺少的工具（如 cmake, g++）
5. 配置 CMake Kit 并开始开发
```

按照以上步骤，你就能在本地 VS Code 中获得完整的容器内开发体验，包括 CMake 编译、代码跳转和调试功能。如果过程中遇到任何问题，欢迎随时补充细节。

# 先编译,再配置解析
1. 编译工程
```
CMAKE_EXPORT_COMPILE_COMMANDS=ON bash build.sh
# 生成文件build_out/compile_commands.json
```
2. 修改CMakePresets.json
注意接下来应当先将CMakePresets.json中的version更改为2, 因为1的版本更高的Cmake已经不支持,如果不做该配置会报错`CMakePresets version 1 is not supported. How would you like to proceed?`
CMakePresets.json中的内容修改如下:
```
{
    "version": 2,
```
3. 创建.vscode/c_cpp_properties.json
```
{
    "configurations": [
        {
            "name": "Linux",
            "compileCommands": "${workspaceFolder}/build_out/compile_commands.json",
            "includePath": [
                "${workspaceFolder}/**",
                "/usr/local/Ascend/cann/include",
                "/usr/local/Ascend/cann/aarch64-linux/include",
                "/usr/local/Ascend/cann/aarch64-linux/ascendc/include",
                "/usr/local/Ascend/cann/aarch64-linux/asc/include",
                "/usr/local/Ascend/cann/aarch64-linux/asc/include/basic_api",
                "/usr/local/Ascend/cann/aarch64-linux/tikcpp"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/aarch64-linux-gnu-g++",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-gcc-arm64"
        }
    ],
    "version": 4
}
```
4. 重新加载窗口并 Rescan Workspace
修改配置后，执行 Ctrl+Shift+P → Developer: Reload Window，然后执行 C/C++: Rescan Workspace，最后在 add_custom.cpp 中测试 Ctrl+点击 #include "kernel_operator.h" 是否能跳转。

# 完整算子生成工程脚本
```
#!/bin/bash
set -e  # 遇到错误立即退出

# ============================================
# 可配置变量（可通过环境变量覆盖）
# ============================================
: "${JSON_FILE:=AddCustom.json}"               # 算子描述文件
: "${SOURCE_DIR:=AddCustomSource}"             # 额外源码目录
: "${OUTPUT_DIR:=AddCustom9}"                  # msopgen 输出目录
: "${TARGET_ARCH:=ai_core-Ascend910B2}"        # 目标芯片
: "${BUILD_SCRIPT:=build.sh}"                  # 构建脚本（位于 OUTPUT_DIR 内）
: "${CANN_ROOT:=/usr/local/Ascend/cann}"       # CANN 安装根路径
: "${VSCODE_DIR:=.vscode}"                     # VSCode 配置目录名
: "${CPP_PROPERTIES_FILE:=c_cpp_properties.json}" # 配置文件名

# ============================================
# 脚本主体
# ============================================

# 保存项目根目录（脚本所在目录）
PROJECT_ROOT="$(pwd)"

echo "▶ 使用配置："
echo "  JSON_FILE       = $JSON_FILE"
echo "  SOURCE_DIR      = $SOURCE_DIR"
echo "  OUTPUT_DIR      = $OUTPUT_DIR"
echo "  TARGET_ARCH     = $TARGET_ARCH"
echo "  CANN_ROOT       = $CANN_ROOT"
echo "  PROJECT_ROOT    = $PROJECT_ROOT"

# 1. 生成算子项目
msopgen gen -i "$JSON_FILE" -c "$TARGET_ARCH" -lan cpp -out "$OUTPUT_DIR"

# 2. 拷贝额外源码（如有）
if [ -d "$SOURCE_DIR" ]; then
    cp -r "$SOURCE_DIR"/* "$OUTPUT_DIR"
else
    echo "⚠ 警告：源码目录 $SOURCE_DIR 不存在，跳过拷贝"
fi

# 3. 进入输出目录，修改 CMakePresets.json 中的 version
cd "$OUTPUT_DIR"
if [ -f "CMakePresets.json" ]; then
    sed -i 's/"version": 1,/"version": 2,/' CMakePresets.json
else
    echo "❌ 错误：CMakePresets.json 不存在于 $OUTPUT_DIR"
    exit 1
fi

# 4. 执行构建（生成 compile_commands.json）
CMAKE_EXPORT_COMPILE_COMMANDS=ON bash "$BUILD_SCRIPT"

# 5. 创建 .vscode/c_cpp_properties.json
mkdir -p "$VSCODE_DIR"

# 生成配置文件（内容来自您的示例，CANN 路径使用变量替换）
cat > "$VSCODE_DIR/$CPP_PROPERTIES_FILE" <<EOF
{
    "configurations": [
        {
            "name": "Linux",
            "compileCommands": "\${workspaceFolder}/build_out/compile_commands.json",
            "includePath": [
                "\${workspaceFolder}/**",
                "${CANN_ROOT}/include",
                "${CANN_ROOT}/aarch64-linux/include",
                "${CANN_ROOT}/aarch64-linux/ascendc/include",
                "${CANN_ROOT}/aarch64-linux/asc/include",
                "${CANN_ROOT}/aarch64-linux/asc/include/basic_api",
                "${CANN_ROOT}/aarch64-linux/tikcpp"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/aarch64-linux-gnu-g++",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-gcc-arm64"
        }
    ],
    "version": 4
}
EOF

echo "✅ 已生成 $VSCODE_DIR/$CPP_PROPERTIES_FILE"
echo "🎉 全部操作完成！"
```
# 拉起容器脚本
start_root.sh
```
#!/bin/bash
# 文件名: start.sh
# 用法:
#   ./start.sh              # 启动/确保容器运行
#   ./start.sh exec <cmd>   # 在容器中执行命令（自动加载环境）
#   ./start.sh shell        # 进入容器交互式shell

CONTAINER_NAME="ascend_dev_910b"
IMAGE_NAME="swr.cn-south-1.myhuaweicloud.com/ascendhub/cann:9.0.0-910b-ubuntu22.04-py3.11"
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
git config --global --add safe.directory /home/qianlong/workspace/cann/samples 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/cann-samples 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/pytorch 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/cann-learning-hub 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/cann-recipes-infer 2>/dev/null
git config --global --add safe.directory /home/qianlong/workspace/cann/cannbot-skills 2>/dev/null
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
            -v ${HOME}/.ssh:/root/.ssh \
            -v ${WORK_DIR}:${WORK_DIR} \
            -v /tmp/cann_env.sh:/tmp/cann_env.sh \
            -w ${WORK_DIR} \
            ${IMAGE_NAME} \
            tail -f /dev/null
        # 从宿主机读取 Git 用户信息并设置到容器内
        USER_NAME=$(git config --get user.name 2>/dev/null || echo "")
        USER_EMAIL=$(git config --get user.email 2>/dev/null || echo "")
        [ -n "$USER_NAME" ] && docker exec ${CONTAINER_NAME} git config --global user.name "$USER_NAME"
        [ -n "$USER_EMAIL" ] && docker exec ${CONTAINER_NAME} git config --global user.email "$USER_EMAIL"        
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
        docker exec -it ${CONTAINER_NAME} /bin/bash --init-file /tmp/cann_env.sh
        ;;
    *)
        echo "容器 ${CONTAINER_NAME} 已就绪 (running)"
        echo "用法: $0 exec <cmd>  - 在容器中执行命令"
        echo "      $0 shell       - 进入容器交互式shell"
        ;;
esac
```


