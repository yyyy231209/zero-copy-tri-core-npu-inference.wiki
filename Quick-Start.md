# 1. 快速开始 / Quick Start

> **目标**：30 分钟内从"拿到代码"到"模型推理跑通，看到检测结果"
> **前提**：RK3588 开发板 + 已装好的系统 + 一个测试输入（图片或视频）

---

## ⏱️ 时间预估 / Time Estimate

| 步骤 | 时间 | 说明 |
|---|---|---|
| 1. 下载代码 | 1 分钟 | git clone |
| 2. 安装依赖 | 5 分钟 | RKNN Runtime + RGA |
| 3. 编译 | 2~3 分钟 | cmake + make |
| 4. 探测模型 | 1 分钟 | model_probe |
| 5. 跑演示 | 2 分钟 | video_demo 300 帧 |
| **合计** | **~15 分钟** | 不含系统安装 |

---

## 📋 前置检查 / Prerequisites

- ✅ **RK3588 开发板**（需 3 核 NPU，RK3588 全系具备）
- ✅ **已装好的 Linux 系统**（Debian/Ubuntu aarch64）
- ✅ **RKNN Runtime**（`librknnrt.so`，见 [3. 软件环境](Software-Setup)）
- ✅ **RGA**（`librga.so`）
- ✅ **测试输入**：仓库自带 `input/panorama_source.jpg`

> **❓ 没有全景上游？** 本项目可独立运行（用图片/视频模拟上游输入），接入全景 DMA-BUF 见 [2. 硬件准备](Hardware-Setup) 和 [8. API 参考](API-Reference)。

---

## 🚀 Step 1：下载代码 / Clone Repository

```bash
# 在 RK3588 板上执行：从仓库主页获取代码后
cd zero-copy-tri-core-npu-inference
```

**你会看到**：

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

---

## 📦 Step 2：安装依赖 / Install Dependencies

```bash
# 系统包
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    cmake \
    pkg-config \
    libopencv-dev
```

### RKNN Runtime（关键）

RKNN Runtime 由 Rockchip 提供（`librknnrt.so`），从官方 RKNN SDK 或板卡厂商镜像获取：

```bash
# 验证是否已安装
ldconfig -p | grep rknnrt
# 期望：librknnrt.so

# 若没有，从 RKNN SDK 安装（见 Software-Setup 详细步骤）
```

### RGA

```bash
# 验证
ldconfig -p | grep rga
# 期望：librga.so
```

详细步骤见 [3. 软件环境](Software-Setup)。

---

## 🔧 Step 3：编译 / Build

```bash
cd ~/zero-copy-tri-core-npu-inference

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
```

**成功标志**：

```
build/
├── libnpu_detect_core.a      # 核心静态库
├── video_demo                # 视频演示
├── model_probe               # 模型探针
├── make_test_video           # 测试视频生成
└── 9 个 *_test               # 测试程序
```

**❌ 编译失败？** 看 [7. 常见问题 - 编译错误](FAQ-and-Troubleshooting)。

---

## 🔍 Step 4：探测模型 / Probe the Model

```bash
# 打印 best.rknn 的真实张量（输入/输出名称、尺寸、量化参数）
./build/model_probe models/best.rknn
```

**你会看到**（关键信息）：

```
input: 1×1024×1024×3 NHWC INT8 AFFINE (zp=-128, scale=0.003921568859)
output: 9 个张量（3 组 P3/P4/P5 head：bbox/score/ReduceSum）
如 output[0]: 1×64×128×128
```

**为什么先跑这一步？** 换模型前必须确认输入尺寸和输出结构，否则推理会失败或解码错误。

---

## ▶️ Step 5：跑通推理 / Run Inference

### 5.1 快速验证（外部 DMA 接入契约）

```bash
# 用静态图片模拟全景上游，验证 submit_external 契约
./build/external_dma_test models/best.rknn input/panorama_source.jpg
```

**成功标志**：回调次数正确、frame_id 正确、输出一致。

### 5.2 生成 300 帧无损测试视频（回归用）

```bash
./build/make_test_video \
  input/panorama_source.jpg \
  input/panorama_300f_30fps_ffv1.mkv \
  300 30 FFV1 1
```

### 5.3 300 帧完整演示（Packed 布局，默认 6 Worker）

```bash
./build/video_demo models/best.rknn \
  input/panorama_300f_30fps_ffv1.mkv \
  output/panorama_detect_300f.mp4 300 avc1 0.25 \
  tests/artifacts/video/formal_300.txt packed
```

**成功标志**：输出视频带检测框，报告文件显示约 **30.82 FPS**。

### 5.4 三 Worker 约束部署对比

```bash
./build/video_demo models/best.rknn \
  input/panorama_300f_30fps_ffv1.mkv \
  output/panorama_detect_3w.mp4 300 avc1 0.25 \
  tests/artifacts/video/three_worker.txt packed 3
```

---

## ✅ 完成！ / Done!

**接下来可以**：

| 你想... | 去这里 |
|---|---|
| 理解 PackedStrips/三核原理 | [5. 架构详解](Architecture-Deep-Dive) |
| 换 P2 模型 | [4. 模型指南](Model-Guide) |
| 接入全景上游 | [2. 硬件准备](Hardware-Setup) + [8. API 参考](API-Reference) |
| 压榨性能 | [6. 性能调优](Performance-Tuning) |
| 跑单元测试 | `ctest --test-dir build --output-on-failure` |

---

## 🆘 遇到问题？

先查 [7. 常见问题](FAQ-and-Troubleshooting)，没有答案去仓库 Issues 提问（附硬件环境 + 错误日志）。

---

**上一页**：[Home](Home) | **下一页**：[2. 硬件准备](Hardware-Setup)
