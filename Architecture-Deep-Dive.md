# 5. 架构详解 / Architecture Deep-Dive

> **目标**：理解 PackedStrips 打包、三核并行、槽状态机、DMA-BUF 生命周期
> **适合**：想改代码、想集成、想面试讲清楚原理的工程师

---

## 🔗 全链路数据流 / End-to-End Data Flow

```text
上游全景模块
  │  2248×330 BGR DMA-BUF（6 槽池）
  ▼
NpuPool::submit_external()   ← 借用上游 fd（release callback 归还）
  │
  ▼
┌────────────────────────────────────────────┐
│ RGA: 复制到 2248×1024 画布 (0,347)         │
│ RGA: 3 条带打包 → 1024×1024 RGB            │
│      [strip0 y=0] [strip1 y=347] [strip2 y=694] │
│      （17 行 guard band 隔离）              │
└────────────────────────────────────────────┘
  │
  ▼
┌────────────────────────────────────────────┐
│ Worker 0 (CORE_0): 帧 N   → 1 次 RKNN 推理 │
│ Worker 1 (CORE_1): 帧 N+1 → 1 次 RKNN 推理 │
│ Worker 2 (CORE_2): 帧 N+2 → 1 次 RKNN 推理 │
│ （默认 6 Worker：0/3→CORE_0, 1/4→CORE_1,   │
│                 2/5→CORE_2）               │
└────────────────────────────────────────────┘
  │  量化输出（INT8 NCHW）
  ▼
CPU: YOLOv8 解码 → 条带归属 → 全局映射 → 类别感知 NMS
  │
  ▼
RGA: 绘制检测框 → 2248×1024 BGR 画布（READY）
  │
  ▼
Writer: 按 frame_id 重排 → 编码器 / 显示
```

**全链路零拷贝**：上游 fd → RGA（GPU 侧）→ RKNN DMA 绑定 → 输出画布，图像像素**没有一次 CPU memcpy**。

---

## 🎯 PackedStrips 打包原理 / PackedStrips Packing

### 为什么需要打包？/ Why Pack?

隧道全景图是 **2248×330 的细长条**，而 NPU 输入需要正方形（1024×1024）：

```text
传统做法（Legacy）：                 Packed 做法：
┌─────────┐  ┌─────────┐  ┌─────────┐   ┌──────────────────┐
│ 1024×330│  │ 1024×330│  │ 1024×330│   │ 1024×1024 打包    │
│ 条带 0   │  │ 条带 1   │  │ 条带 2   │   │ ┌──────────────┐ │
│         │  │         │  │         │   │ │ strip0 y=0   │ │
│         │  │         │  │         │   │ ├──────────────┤ │
│         │  │         │  │         │   │ │ guard 17行    │ │
│         │  │         │  │         │   │ ├──────────────┤ │
│         │  │         │  │         │   │ │ strip1 y=347 │ │
│         │  │         │  │         │   │ ├──────────────┤ │
│         │  │         │  │         │   │ │ guard 17行    │ │
│         │  │         │  │         │   │ ├──────────────┤ │
│         │  │         │  │         │   │ │ strip2 y=694 │ │
│         │  │         │  │         │   │ └──────────────┘ │
└─────────┘  └─────────┘  └─────────┘   └──────────────────┘
  3 次推理/帧                            1 次推理/帧
```

### 几何契约 / Geometry Contract

| 项 | 值 |
|---|---|
| source | 2248×330 BGR888（全景输出） |
| canvas | 2248×1024 BGR888（带 padding + 检测框） |
| source ROI | `(0, 347, 2248, 330)` |
| tile 0 / 1 / 2 | origin_x = `0 / 612 / 1224`（各 1024×1024） |
| 相邻重叠 | 412 px |
| 打包输入 | 1024×1024 RGB，strip y = `0 / 347 / 694` |
| guard band | 17 行全黑（条带间） |
| 局部→全局 | x += `origin_x`，y 不变，裁剪到 `[0,2248)×[0,1024)` |

### 为什么 17 行 guard band？/ Why 17 Guard Rows?

- 防止模型在条带边界产生**跨带误检框**
- 后处理按框中心归类到所属条带
- 17 行全黑 = 净空区，模型不会在其中产生有效检测

---

## 🧵 三核并行模型 / Tri-Core Parallelism

### Worker 与核心绑定 / Worker-Core Binding

```cpp
// npu_pool.cpp 中核心映射逻辑
const NpuCore core = index % 3U == 0U ? NpuCore::kCore0
                   : index % 3U == 1U ? NpuCore::kCore1
                                      : NpuCore::kCore2;
```

| Worker 数 | 绑定 | 说明 |
|---|---|---|
| 3 | 0→CORE_0, 1→CORE_1, 2→CORE_2 | 每核 1 Worker |
| **6（默认）** | 0/3→CORE_0, 1/4→CORE_1, 2/5→CORE_2 | 每核 2 Worker（共享） |

**为什么 6 Worker 反而更好？** 推理包含等待（内存/调度），2 个 Worker 共享 1 核可**重叠等待期**，提高核心利用率。部署时需监控内存（6 个 RKNN context 常驻）。

### 线程模型 / Thread Model

```text
Reader / 上游 Producer
  → free FrameSlot 池（6 槽）
  → bounded job FIFO（FrameSlot*）
  → Worker 0 (CORE_0) ─┐
     Worker 1 (CORE_1) ─┤ 并行推理不同帧
     Worker 2 (CORE_2) ─┘
  → out-of-order ready FIFO
  → frame_id 重排窗口（主线程只写 next_frame_id）
  → Writer / 编码器
  → FrameSlot 归还 free 池
```

**关键规则**：主线程**不能**按 Worker 完成先后直接写输出；已完成槽位留在重排窗口中按 `frame_id` 顺序消费。

---

## 🗂️ 槽状态机 / Slot State Machine

### FrameSlot 生命周期 / FrameSlot Lifecycle

```text
FREE → FILLING → QUEUED → PROCESSING → READY → WRITING → FREE
                   \             \          \
                    +-----------> ERROR <----+
                                   |
                                   +-> FREE (统一清理后)
```

| 状态 | 含义 | 谁转换 |
|---|---|---|
| FREE | 空闲，可 acquire | Reader/池 |
| FILLING | 正在填入数据 | Reader |
| QUEUED | 已入 job 队列 | Reader |
| PROCESSING | Worker 推理中 | Worker |
| READY | 推理完成可消费 | Worker |
| WRITING | Writer 正在读 | Writer |
| ERROR | 出错（统一清理） | 任意 |

**规则**：
1. 所有状态转换在 `NpuPool` 状态锁下
2. Worker **不得**把 PROCESSING 槽直接归还 FREE
3. 未发布槽（acquire 后未 submit）用 `recycle_unpublished` 重置

### 为什么 6 槽？/ Why 6 Slots?

- 3 个 Worker 并行处理 → 至少 3 个 PROCESSING
- + 1 FILLING + 1 READY 待消费 + 1 缓冲 = 6
- 下游（编码器）慢时也能缓冲 ~200ms（30 FPS 下）

---

## 📦 零拷贝推理 / Zero-Copy Inference

### rknn_set_io_mem DMA 绑定 / DMA-Bound I/O

```cpp
// 伪代码：把 DMA-BUF 直接绑定为 RKNN 输入（非 pass-through）
rknn_tensor_mem* input_mem = rknn_create_mem_from_fd(
    context, input_dma_fd, fd_size);
rknn_set_io_mem(context, input_mem, &input_attr);
// NPU 直接 DMA 读输入，不经过 CPU 拷贝
```

**对比**：

```text
传统 pass-through：CPU 把输入 memcpy 到 rknn_inputs → NPU 读
本项目 DMA 绑定：   NPU 直接 DMA 读 DMA-BUF（0 拷贝）
```

### 一致性验证 / Equivalence Verification

```cpp
// single_tile_test：DMA 绑定路径 vs 传统基线路径
// 全部量化输出逐元素比较
raw_max_qdiff = 0   // ← 零拷贝路径与传统路径完全一致
```

**意义**：零拷贝不是"近似"，而是**逐位一致**——可以放心在生产中使用。

---

## 🔄 DMA-BUF 生命周期 / DMA-BUF Lifecycle

```text
上游 acquire() 全景槽
  → submit_external(slot, fd, ...)   ← 所有权转移给本模块
  → RGA 同步复制（源 → canvas + 打包）
  → release callback（通知上游可复用）
  → Worker 推理（用私有 canvas，不再碰上游 fd）
  → 输出画布 READY
```

**所有权规则**：
1. `submit_external()` 返回 0 才表示所有权转移
2. release callback 在 **RGA 复制完成后**触发（不等推理结束）
3. callback 必须 `noexcept`、快速、不阻塞
4. 提交错误不触发 callback，池自动回收槽

---

## 🧩 模型无关设计 / Model-Agnostic Design

```text
IDetector（接口）
  ├── RknnDetector        ← RKNN 实现（context/io_mem/张量查询）
  │     └── YoloV8DetectAdapter  ← YOLOv8 解码（head 识别/DFL/NMS）
  └── （未来）其他实现    ← 换模型/换框架只需新实现
```

| 层 | 职责 | 换模型影响 |
|---|---|---|
| `NpuPool` | 线程池/槽/状态机 | 无 |
| `NpuWorker` | Worker 线程 | 无 |
| `RgaTiler` | RGA 操作 | 无（输入尺寸不变） |
| `RknnDetector` | RKNN 封装 | 无（通用） |
| `ModelAdapter` | 解码/后处理 | **改这里** |

---

## 🏷️ 常量参考 / Constants Reference

```cpp
// 几何
source:       2248×330 BGR888
canvas:       2248×1024 BGR888
source ROI:   (0, 347, 2248, 330)
tile origin:  0 / 612 / 1224
overlap:      412 px
packed input: 1024×1024 RGB, strip y = 0/347/694, guard 17

// 并发
kFrameSlotCapacity = 6
worker 默认 = 6（3 核共享）
core 映射 = index % 3

// 模型
input: 1×1024×1024×3 NHWC INT8 (zp=-128, scale=1/255)
output: 9 个（P3/P4/P5 × bbox/score/ReduceSum）
```

---

**上一页**：[4. 模型指南](Model-Guide) | **下一页**：[6. 性能调优](Performance-Tuning)
