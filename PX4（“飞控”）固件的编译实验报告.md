# PX4（“飞控”）固件的编译实验报告

​	本试验在 macOS（Apple Silicon）系统上，基于 Apple M4 芯片，从零开始搭建 PX4 飞控固件开发环境，完成arm-none-eabi-gcc嵌入式交叉编译环境的配置，并成功编译出适用于 **Pixhawk 4 / FMUv5** 飞控硬件（`.px4` 固件文件）的完整步骤。整个过程未涉及仿真，仅聚焦于交叉编译工具链的配置和固件生成。

​	使用 ARM 原生环境 + 按需调用 x86 工具

​	**PX4** 是一款**开源的自动驾驶系统**（通常称为“飞控”），专门用于无人机、无人车、水下机器人等自主移动设备。它提供了完整的飞行控制、导航、传感器融合、任务规划等功能，被全球众多科研机构、商业公司和爱好者广泛使用。

​	PX4 的核心代码运行在**嵌入式硬件**上（比如 Pixhawk 系列飞控板），这些硬件通常采用 **ARM Cortex-M 系列处理器**（如 STM32F4/F7/H7 等）。因此，无法直接在 macOS 电脑上运行飞控程序，而是需要**在电脑上编译出可在 ARM 芯片上运行的二进制固件**，然后将其烧录到飞控板中。



### 一、**安装 Xcode 命令行工具**

用于提供`git`、`make`和 Apple`clang`编译器：

![image-20260418162935489](/Users/zzy/Library/Application Support/typora-user-images/image-20260418162935489.png)

### 二、安装 Homebrew

用于获取 macOS 的包管理器，用于后续安装 PX4 工具链及依赖

由于本机已安装，跳过该步骤



### 三、修改文件打开数量限制（避免编译崩溃）

**PX4**版本会同时打开多个文件，而 macOS 的默认限制 (256) 太低——`"LD: too many open files"`如果不提高限制，可能会出现错误。

```
echo ulimit -S -n 2048 >> ~/.zshenv
```



### 四、强制 pip3 指向系统 Python

确认 Python 3 已安装（PX4 构建脚本依赖 Python 3）。

```
echo '# Point pip3 to MacOS system python 3 pip' >> ~/.zshenv
echo 'alias pip3=/usr/bin/pip3' >> ~/.zshenv
```

- 关闭并重新打开 终端 使配置生效。



### 五、下载 PX4 完整源代码

使用 git clone 命令下载 PX4 完整源代码，并且初始化/更新所有子模块（驱动、中间件等）

```
git clone https://github.com/PX4/PX4-Autopilot.git
cd PX4-Autopilot
git submodule update --init --recursive --force
```



### 六、安装开发工具链

ARM 交叉编译器 `arm-gcc-bin@13`、`cmake`、`ninja`、`ccache`，以及 Python 依赖包（`requirements.txt`）。
```
./Tools/setup/macos.sh
```



`	arm-none-eabi-gcc` 是一个专为 ARM 架构（如 Cortex-M 系列）微控制器设计的交叉编译工具链。它主要用于编译生成能在 STM32F4、STM32F7 等真实飞控硬件上运行的固件。

| **SITL 仿真目标** `make px4_sitl gazebo-classic` | **不需要** | macOS 系统自带的 `clang` / `gcc`   |
| ------------------------------------------------ | ---------- | ---------------------------------- |
| **硬件目标** 例如 `make px4_fmu-v5_default`      | **需要**   | 交叉编译工具链 `arm-none-eabi-gcc` |



![image-20260418200431966](/Users/zzy/Library/Application Support/typora-user-images/image-20260418200431966.png)

`cmake`是一个跨平台的构建工具，用于管理项目的编译过程，不直接编译代码，而是生成标准的构建文件（如 Makefile），能够简化依赖管理，自动检测库文件、头文件路径、配置编译选项，避免手动编写复杂的构建规则

- **与PX4的关系**：PX4使用CMake配置编译参数、选择硬件平台、管理模块开关，执行`make`前会调用CMake分析项目结构。
- **工作流程**：开发者写`CMakeLists.txt`描述项目 → CMake生成原生构建脚本 → 执行`make`或`ninja`完成编译。



## 七、编译出固件

![image-20260418204056510](/Users/zzy/Library/Application Support/typora-user-images/image-20260418204056510.png)

**编译目标产物：**在 PX4-Antopilot /build /x4_fmu-v5_default ，存放刚刚成功编译的用于 Pixhawk4、FMUv5 飞控的固件以及相关文件

​	固件文件：`px4_fmu-v5_default.px4 ` （px4 的通用格式）或`px4_fmu-v5_default.bin`（通常更小，适用于直接烧录）

​	调试文件：`px4_fmu-v5_default.elf`是一个包含调试符号的文件，体积较大，主要在出现问题时用于高级调试

​	其他编译过程中产生的各种中间文件和链接文件

**后续使用方式：**

​	仅需固件文件：`px4_fmu-v5_default.px4 `或`px4_fmu-v5_default.bin`

​	烧录到飞控：使用 make 命令进行烧录 `make px4_fmu-v5_default upload`将固件烧录到通过 usb 连接的飞控板中

