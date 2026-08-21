# 2. 硬件准备 / Hardware Setup

> **目标**：理解本项目对硬件的要求，以及如何接入上游全景 DMA-BUF
> **核心**：RK3588 的 3 核 NPU + 与全景模块的内存共享

---

## 🔧 硬件要求 / Hardware Requirements

| 组件 | 要求 | 说明 |
|---|---|---|
| **RK3588 开发板** | 3 核 NPU（6 TOPS） | RK3588 全系具备（Firefly / Orange Pi / Radxa 等） |
| **内存** | ≥ 4GB（推荐 8GB） | 6 槽 FrameSlot + 6 Worker context 常驻 |
| **存储** | eMMC ≥ 8GB | 模型 + 系统 + 测试视频 |
| **上游全景模块** | 2248×330 BGR DMA-BUF 输出 | 本项目消费的对象 |

> **💡 为什么必须 RK3588？**
> 3 核 NPU（`CORE_0/1/2`）是本项目三核并行的基础。RK3568 只有 1 核 NPU、RK3576 有 6 核但 API 不同——本项目按 RK3588 的 `rknn_set_core_mask` 设计。

---

## 🔗 与全景模块的关系 / Relationship with Panorama

### 部署拓扑 / Deployment Topology

```text
┌─────────────────────────────┐
│ RK3588 板（同一块！）         │
│                             │
│  ┌───────────────────────┐  │
│  │ 全景拼接模块            │  │
│  │ (zero-copy-vpu-gpu-    │  │
│  │  rga-stitch)           │  │
│  │ 4×摄像头 → 2248×330    │  │
│  │ BGR DMA-BUF            │  │
│  └──────────┬────────────┘  │
│             │ 内存共享       │
│             ▼              │
│  ┌───────────────────────┐  │
│  │ 本模块（NPU 裂缝检测）  │  │
│  │ NpuPool → 3 核推理     │  │
│  │ → 2248×1024 检测画布   │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

**关键点**：两个模块运行在**同一块 RK3588** 上，通过 **DMA-BUF fd 共享内存**（不经过 CPU 拷贝、不经过文件系统）。

### 内存共享方式 / Memory Sharing

| 项 | 值 |
|---|---|
| 上游输出 | 2248×330 BGR888 DMA-BUF |
| 共享机制 | `submit_external()` 借用上游 fd |
| 归还机制 | release callback（RGA 复制完成后触发） |
| 上游要求 | 至少 6 槽输出池（全景模块默认满足） |

**⚠️ 上游单缓冲不行**：如果全景模块只有一个不断被覆盖的输出 DMA，不能直接接入（本模块异步处理中上游已覆盖）。必须多槽池或引用计数。

---

## 📊 资源占用估算 / Resource Footprint

| 资源 | 估算 | 说明 |
|---|---|---|
| NPU 核 | 3 核全用 | 3 Worker 各绑 1 核；默认 6 Worker 共享 |
| CPU | ~1-2 核 | 解码 + 后处理 + NMS（NPU 推理不占 CPU） |
| GPU | 无 | 本项目不用 GPU（RGA 替代） |
| 内存 | ~300-500MB | 6 槽 × 画布 + 6 × RKNN context |

---

## 🧊 散热 / Thermal

3 核 NPU 满载推理 + 全景管线同时运行时，整板功耗约 **12-15W**。建议：

- 散热片（覆盖 CPU+NPU 区域）
- 长时间运行加风扇
- 监控温度：`cat /sys/class/thermal/thermal_zone0/temp`

---

## 🛒 部署清单 / Deployment Checklist

```
✅ RK3588 开发板（3 核 NPU）
✅ 4×USB 摄像头（全景模块用）
✅ 上游全景模块已跑通（输出 2248×330 BGR DMA-BUF）
✅ 本模块已编译（见 Quick-Start）
✅ models/best.rknn 已就位
✅ 至少 6 槽输出池的上游（全景模块默认满足）
```

---

**上一页**：[1. 快速开始](Quick-Start) | **下一页**：[3. 软件环境](Software-Setup)
