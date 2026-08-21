# RK3588 三核 NPU 隧道裂缝检测 · Wiki

> **Tri-Core NPU Tunnel Crack Detection on Rockchip RK3588**
> 消费全景拼接上游的 DMA-BUF 输出，PackedStrips 打包 + 三核并行推理 + RGA 硬件绘制，全程零拷贝

---

## 🚀 这个项目能做什么 / What This Project Does

在 **RK3588** 上，把全景拼接模块的 **2248×330 BGR DMA-BUF** 输出实时喂给 **3 核 NPU** 做隧道裂缝检测：

- 🎯 **PackedStrips 三合一**：3 个条带打包进 1 个 1024×1024 输入，**每帧只推理 1 次**（传统 3 次）→ **~2.9× 性能提升**
- 🚀 **三核并行**：3 个 Worker 分别绑定 `CORE_0/1/2`，同时处理不同帧
- 📦 **DMA-BUF 全链路零拷贝**：全景 fd → RGA 画布 → `rknn_set_io_mem` 绑定 → BGR 检测画布
- 📊 **实测性能**：Legacy 10.7~10.8 FPS → **Packed 30.82 FPS**（流式吞吐）

---

## 📖 Wiki 导航 / Navigation

### 🟢 入门路径（30 分钟跑通 / Getting Started）

| 页面 | 你将学会 | 适合 |
|---|---|---|
| **[1. 快速开始](Quick-Start)** | 最短的"下载→编译→模型推理→看到检测结果"路径 | 第一次接触本项目 |
| **[2. 硬件准备](Hardware-Setup)** | RK3588 NPU 要求、上游全景接入、存储需求 | 还没跑过 |
| **[3. 软件环境](Software-Setup)** | RKNN Runtime、RGA、CMake 构建配置 | 系统刚装好 |

### 🟡 进阶路径（理解原理 / Understanding）

| 页面 | 你将学会 | 适合 |
|---|---|---|
| **[4. 模型指南](Model-Guide)** | best.rknn 张量结构、model_probe 用法、换 P2 模型 | 想换模型 |
| **[5. 架构详解](Architecture-Deep-Dive)** | PackedStrips 原理、三核线程模型、槽状态机、DMA-BUF 生命周期 | 想改代码 |
| **[6. 性能调优](Performance-Tuning)** | 30.82 FPS 怎么来的、瓶颈在哪、怎么再压 | 想压榨性能 |

### 🔴 参考路径（查问题 / Reference）

| 页面 | 你将找到 | 适合 |
|---|---|---|
| **[7. 常见问题](FAQ-and-Troubleshooting)** | 编译失败、模型加载失败、性能低、上游接入问题 | 遇到问题时 |
| **[8. API 参考](API-Reference)** | `NpuPool` 接口详解、`submit_external` 契约、槽状态机 | 集成到自己项目 |

---

## 🎯 关键特性 / Key Features

| 特性 | 说明 |
|---|---|
| 🎯 **PackedStrips 打包推理** | 3×1024×330 条带 → 1×1024×1024 输入，17 行 guard band，每帧 1 次推理 |
| 🚀 **三核 NPU 并行** | 3 长驻 Worker + `rknn_set_core_mask` 绑定 CORE_0/1/2；默认 6 Worker 共享三核 |
| 📦 **零拷贝推理** | `rknn_set_io_mem` DMA 绑定（非 pass-through），`raw_max_qdiff=0` 验证 |
| 🔗 **上游全景接入** | `submit_external()` 借用全景 6 槽 DMA-BUF 池，release callback 精确归还 |
| 🎨 **RGA 硬件加速** | RGA 清画布/复制/打包/绘制检测框，CPU 只做解码与 NMS |
| 🧩 **模型无关适配器** | `IDetector` 隐藏张量细节；换 P2 模型只改 `ModelAdapter` |
| 🛡️ **严格并发契约** | 6 槽 FrameSlot 状态机 + 乱序 ready + `frame_id` 重排窗口 |

---

## 📊 性能数据 / Performance

| 指标 | Legacy（每帧 3 次推理） | **Packed（每帧 1 次推理）** |
|---|---|---|
| 300 帧流式吞吐 | 10.7~10.8 FPS | **30.82 FPS** |
| 含文件封装 | — | 29.12 FPS |
| 提升 | — | **~2.9×** |

| 项 | 值 |
|---|---|
| 平均每 Worker 每帧 | 95.681 ms |
| 零拷贝 vs 传统基线 | `raw_max_qdiff=0`（逐元素一致） |
| 验证方式 | 300 帧 FFV1 无损回归 |

详见 **[6. 性能调优](Performance-Tuning)**。

---

## 🔗 相关项目 / Related Projects

| 项目 | 关系 | 链接 |
|---|---|---|
| [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch) | 上游：全景拼接输出 2248×330 DMA-BUF | 同系列上游仓库 |
| rockchip-linux/mpp | 上游依赖：VPU 硬解码 | [GitHub](https://github.com/rockchip-linux/mpp) |
| airockchip/rknn-toolkit2 | 依赖：RKNN 模型转换/部署工具链 | [GitHub](https://github.com/airockchip/rknn-toolkit2) |

---

## 🙋 我该从哪开始？ / Where to Start

| 你是... | 从这里开始 |
|---|---|
| 第一次接触 RKNN | [1. 快速开始](Quick-Start) |
| 想接入全景上游 | [2. 硬件准备](Hardware-Setup) |
| 想换 P2 模型 | [4. 模型指南](Model-Guide) |
| 想理解零拷贝推理 | [5. 架构详解](Architecture-Deep-Dive) |
| 遇到问题了 | [7. 常见问题](FAQ-and-Troubleshooting) |

---

## 📄 License

MIT License — 详见仓库根目录 `LICENSE`

---

> **💡 提示**：本项目是**下游消费者**——它消费全景项目的输出。想完整跑通"全景+检测"，需要同时部署两个仓库。
