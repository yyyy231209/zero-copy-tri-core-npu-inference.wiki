# 软件环境

核心静态库只依赖 RKNN Runtime、RGA 和系统线程库；OpenCV 主要供演示程序与测试使用。安装时应先区分“核心运行依赖”和“仓库工具依赖”，避免为了跑库本身引入不必要的包。

## 依赖总览

| 依赖 | 类型 | 来源 | 是否必须 |
|---|---|---|---|
| GCC (C++17) | 编译 | 系统 apt | 必须 |
| CMake ≥ 3.10 | 编译 | 系统 apt | 必须 |
| RKNN Runtime (`librknnrt.so`) | 运行 | Rockchip RKNN SDK | 必须（核心） |
| RGA (`librga.so`) | 运行 | 系统自带或官方源码 | 必须（核心） |
| OpenCV | 运行（仅演示/测试） | 系统 apt | 可选（apps/tests 用） |
| rknn_api.h | 编译 | 本仓库 `third_party/` 自带 | 已提供 |

## 1. 系统包

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    cmake \
    pkg-config \
    libopencv-dev
```

| 包 | 作用 |
|---|---|
| `build-essential` | g++、make 等 |
| `cmake` | 构建系统（≥ 3.10） |
| `libopencv-dev` | 仅 video_demo/make_test_video/测试使用；核心库 `npu_detect_core` 不依赖 OpenCV |

## 2. RKNN Runtime

Rockchip RKNN Runtime 通过 RKNN SDK 提供（`librknnrt.so`）：

| 来源 | 说明 |
|---|---|
| RKNN SDK（官方） | 从 Rockchip 官方下载（含 runtime + 工具链） |
| 板卡厂商镜像 | Firefly/Orange Pi 等厂商系统可能预装 |
| airockchip/rknn-toolkit2 | 官方工具链仓库（含 runtime 发布） |

验证是否已安装：

```bash
ldconfig -p | grep rknnrt
# 期望：librknnrt.so
```

头文件：本项目自带 `third_party/rknn/include/rknn_api.h`（Rockchip 官方头文件），无需额外安装。CMake 自动查找：

```cmake
# CMakeLists.txt 中
find_path(RKNNRT_INCLUDE_DIR rknn_api.h ...)
find_library(RKNNRT_LIB rknnrt ...)
```

如果用的是新版 SDK，也可以用系统安装的头文件覆盖（改 CMake 的查找路径）。

## 3. RGA

```bash
# 验证
ldconfig -p | grep rga
# 期望：librga.so

# 如果没有，从官方源码编译：
cd ~
git clone https://github.com/airockchip/librga.git
cd librga
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

## 4. 构建

```bash
cd ~/zero-copy-tri-core-npu-inference
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
```

CMake 结构：

```text
npu_detect_core (STATIC 库)          ← 7 个 src/*.cpp
  ├── 链接: librknnrt.so + librga + pthread + dl
  ├── include/: 11 个头文件（PUBLIC）
  │
  ├── apps/                          ← 3 个可执行
  │   ├── video_demo
  │   ├── model_probe
  │   └── make_test_video
  │
  └── tests/                         ← 9 个测试
      ├── 3 个纯逻辑（ctest 注册）：
      │   interface_contract_test
      │   global_postprocess_test
      │   packed_postprocess_test
      └── 6 个硬件测试（需 RKNN/RGA）：
          geometry_test / packed_geometry_test / single_tile_test
          rga_draw_test / three_core_test / external_dma_test
```

纯逻辑测试：

```bash
ctest --test-dir build --output-on-failure
# 3 个测试：队列/槽/状态机契约、全局映射+NMS、Packed 后处理
```

> 硬件测试（RKNN/RGA 依赖）不在 ctest 中注册，需在板端手动运行。

## 验证清单

```bash
# 1. 编译器
g++ --version | head -1              # GCC 10+ (aarch64)

# 2. RKNN Runtime
ldconfig -p | grep rknnrt            # librknnrt.so

# 3. RGA
ldconfig -p | grep rga               # librga.so

# 4. 头文件（仓库自带）
ls third_party/rknn/include/rknn_api.h

# 5. 模型
ls models/best.rknn

# 6. 构建
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
```

全部通过后，回[快速开始](Quick-Start)第 4 步继续。

## 常见环境问题

| 症状 | 原因 | 解决 |
|---|---|---|
| `ldconfig` 找不到 librknnrt.so | RKNN Runtime 未安装或不在搜索路径 | 安装 RKNN SDK runtime；或 `echo "/usr/local/lib" \| sudo tee /etc/ld.so.conf.d/rknn.conf && sudo ldconfig` |
| CMake 报 `RKNNRT_LIB not found` | CMake 找不到库 | 手动指定 `-DRKNNRT_LIBRARY=...` 或用 SDK 环境变量 |
| 编译报 rknn_api.h 缺失 | third_party 缺失 | `git submodule update` 或检查 clone 完整性 |
| 运行报 `rga_open failed` | RGA 驱动未加载 | `ls /dev/rga`；查板卡内核模块 |

上一页：[硬件准备](Hardware-Setup) | 下一页：[模型指南](Model-Guide)
