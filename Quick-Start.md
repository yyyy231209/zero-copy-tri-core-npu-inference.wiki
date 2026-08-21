# 快速开始

下面的命令用于在 RK3588 板上完成首次验证：先确认 Runtime 与 RGA，再编译、探测模型，最后用仓库输入跑一次外部 DMA-BUF 契约测试。接入真实全景上游不是本页的前置条件。

## 前置检查

- RK3588 开发板（3 核 NPU，RK3588 全系具备）。
- Debian/Ubuntu aarch64 系统。
- RKNN Runtime（`librknnrt.so`，安装见[软件环境](Software-Setup)）。
- RGA（`librga.so`）。
- 测试输入：仓库自带 `input/panorama_source.jpg`。

没有全景上游也可以独立运行：用图片/视频模拟上游输入即可，接入全景 DMA-BUF 的方式见[硬件准备](Hardware-Setup)和 [API 参考](API-Reference)。

## 1. 下载代码

```bash
# 在 RK3588 板上执行：从仓库主页获取代码后
cd zero-copy-tri-core-npu-inference
```

目录结构：

```
zero-copy-tri-core-npu-inference/
├── src/               # 核心实现（7 文件）
├── include/           # 头文件（11 个）
├── apps/              # 应用程序（video_demo/model_probe/make_test_video）
├── tests/             # 测试（9 个 + artifacts 证据）
├── models/            # 示例模型（best.rknn + mix20）
├── input/             # 测试输入
├── third_party/       # rknn_api.h 官方头文件
├── CMakeLists.txt
└── README.md
```

## 2. 安装依赖

```bash
# 系统包
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    cmake \
    pkg-config \
    libopencv-dev
```

RKNN Runtime 由 Rockchip 提供（`librknnrt.so`），从官方 RKNN SDK 或板卡厂商镜像获取：

```bash
# 验证是否已安装
ldconfig -p | grep rknnrt
# 期望：librknnrt.so

# 若没有，从 RKNN SDK 安装（见 Software-Setup 详细步骤）
```

RGA 同样先验证：

```bash
# 验证
ldconfig -p | grep rga
# 期望：librga.so
```

若都没有，安装步骤见[软件环境](Software-Setup)。

## 3. 编译

```bash
cd ~/zero-copy-tri-core-npu-inference

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
```

编译产物：

```
build/
├── libnpu_detect_core.a      # 核心静态库
├── video_demo                # 视频演示
├── model_probe               # 模型探针
├── make_test_video           # 测试视频生成
└── 9 个 *_test               # 测试程序
```

编译失败时看[常见问题](FAQ-and-Troubleshooting)的编译一节。

## 4. 探测模型

```bash
# 打印 best.rknn 的真实张量（输入/输出名称、尺寸、量化参数）
./build/model_probe models/best.rknn
```

关键信息：

```
input: 1×1024×1024×3 NHWC INT8 AFFINE (zp=-128, scale=0.003921568859)
output: 9 个张量（3 组 P3/P4/P5 head：bbox/score/ReduceSum）
如 output[0]: 1×64×128×128
```

换模型前必须先跑这一步：输入尺寸和输出结构不一致，推理会失败或解码错误。

## 5. 运行推理

先用静态图片模拟全景上游，验证 `submit_external` 契约（回调次数、frame_id、输出一致）：

```bash
# 用静态图片模拟全景上游，验证 submit_external 契约
./build/external_dma_test models/best.rknn input/panorama_source.jpg
```

生成 300 帧无损测试视频（回归用）：

```bash
./build/make_test_video \
  input/panorama_source.jpg \
  input/panorama_300f_30fps_ffv1.mkv \
  300 30 FFV1 1
```

300 帧完整演示（Packed 布局，默认 6 Worker）：

```bash
./build/video_demo models/best.rknn \
  input/panorama_300f_30fps_ffv1.mkv \
  output/panorama_detect_300f.mp4 300 avc1 0.25 \
  tests/artifacts/video/formal_300.txt packed
```

输出视频带检测框，报告文件显示约 30.82 FPS（该数字是 300 帧 FFV1 回归在板端实测值）。

三 Worker 约束部署对比：

```bash
./build/video_demo models/best.rknn \
  input/panorama_300f_30fps_ffv1.mkv \
  output/panorama_detect_3w.mp4 300 avc1 0.25 \
  tests/artifacts/video/three_worker.txt packed 3
```

## 继续阅读

- 理解 PackedStrips 与三核原理：[架构详解](Architecture-Deep-Dive)
- 换 P2 模型：[模型指南](Model-Guide)
- 接入全景上游：[硬件准备](Hardware-Setup) + [API 参考](API-Reference)
- 复测吞吐与 worker 配置：[性能调优](Performance-Tuning)
- 跑单元测试：`ctest --test-dir build --output-on-failure`

遇到问题先查[常见问题](FAQ-and-Troubleshooting)，没有答案去仓库 Issues 提问（附硬件环境 + 错误日志）。

上一页：[首页](Home) | 下一页：[硬件准备](Hardware-Setup)
