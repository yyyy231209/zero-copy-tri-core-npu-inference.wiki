# 8. API 参考 / API Reference

> **目标**：`NpuPool` 完整接口参考，集成到自己的项目时用
> **源码**：`include/npu_pool.h`、`include/detector_types.h`、`include/pipeline_config.h`

---

## 📦 核心类 / Core Classes

```cpp
#include "npu_pool.h"
```

| 类/结构 | 作用 |
|---|---|
| `NpuPool` | 线程池 + 槽管理主类（start/acquire/submit/take_ready/release） |
| `FrameSlot` | 帧槽（状态 + 检测结果 + 时序） |
| `DmaImageView` | DMA-BUF 图像视图（fd + 尺寸 + 格式） |
| `PipelineConfig` | 全配置（几何/条带/阈值/Worker 数） |
| `SourceReleaseCallback` | 上游帧释放回调 |

---

## 🏗️ NpuPool

### 生命周期 / Lifecycle

```cpp
class NpuPool {
public:
    static constexpr std::size_t kMaxWorkerCount = 6;

    explicit NpuPool(PipelineConfig config);   // 构造（不分配资源）
    ~NpuPool();                                // 析构（自动 shutdown）

    int start(const char* model_path);         // 加载模型 + 启动 Worker
    void close_input() noexcept;               // 关闭输入侧
    void shutdown() noexcept;                  // 停止全部 Worker + 清理
};
```

**典型流程**：

```cpp
npu_detect::PipelineConfig config;
npu_detect::NpuPool pool(config);
if (pool.start("models/best.rknn") != 0) {
    // 初始化失败
}
// ... 处理帧 ...
pool.close_input();   // 通知不再有输入
pool.shutdown();      // 等 Worker 结束 + 清理
```

---

## 📥 帧提交 / Frame Submission

### 自有缓冲提交（测试/独立运行用） / Submit (own buffers)

```cpp
// ① 取一个空闲槽
npu_detect::FrameSlot* slot = nullptr;
if (!pool.acquire(slot)) {
    // 池满（下游慢）或已关闭
}

// ② 填入数据并提交
// （写入 slot->source 对应的 DMA-BUF，然后：）
int ret = pool.submit(slot, frame_id, timestamp_ns);
if (ret != 0) {
    // 提交失败，池已回收槽位
}
```

### 外部 DMA-BUF 提交（生产：接全景上游） / Submit External

```cpp
npu_detect::DmaImageView panorama{
    panorama_fd,            // 上游全景的 DMA-BUF fd
    panorama_cpu_mapping,   // 可 nullptr（核心 RGA 路径不依赖 CPU 映射）
    panorama_bytes,
    2248, 330,              // 宽高
    panorama_stride_pixels,
    panorama_height_stride,
    npu_detect::PixelFormat::kBgr888
};

int ret = pool.submit_external(
    slot, panorama, frame_id, timestamp_ns,
    [](void* context, std::uint64_t released_frame_id) noexcept {
        // RGA 同步复制完成后触发；上游可安全复用该帧
        static_cast<PanoramaPool*>(context)->release(released_frame_id);
    },
    &panorama_pool);
if (ret != 0) {
    // 所有权未转移；池已回收 FrameSlot
    panorama_pool.release(frame_id);
}
```

**所有权规则**：
1. `submit_external()` 返回 0 = 所有权转移
2. release callback 在 RGA 复制完成后触发（不等推理结束）
3. callback 在 Worker 线程执行，必须 `noexcept` + 快速
4. 提交错误不触发 callback

### 主动丢帧 / Cancel

```cpp
// acquire 之后、submit 之前主动丢帧
int ret = pool.cancel(slot);   // 仅 kFilling 状态可取消
```

---

## 📤 输出获取 / Output Retrieval

### 乱序就绪队列 / Out-of-Order Ready

```cpp
// Worker 完成顺序不可预测，take_ready 可能乱序
npu_detect::FrameSlot* ready = nullptr;
if (pool.take_ready(ready)) {
    // ready->detections 已填好（YOLOv8 解码后）
    // ready->canvas 是 2248×1024 BGR 画布（带检测框）
}
```

**⚠️ 必须按 `frame_id` 重排**：

```cpp
// 固定窗口重排（6 槽）
std::array<FrameSlot*, 6> reorder_window{};
uint64_t next_frame_id = 0;

while (pool.take_ready(slot)) {
    reorder_window[slot->frame_id % 6] = slot;
    while (reorder_window[next_frame_id % 6] != nullptr) {
        FrameSlot* out = reorder_window[next_frame_id % 6];
        reorder_window[next_frame_id % 6] = nullptr;
        // 处理 out（编码/显示）...
        pool.release(out);
        ++next_frame_id;
    }
}
```

### CPU 访问画布（可选） / CPU Access to Canvas

```cpp
// 若必须用 CPU 读画布（否则直接传 fd 给 RGA/MPP/显示）
pool.sync_canvas_for_cpu(slot);      // DMA → CPU 可见
// ... CPU 读/改 slot->canvas ...
pool.release_canvas_from_cpu(slot);  // CPU → DMA
```

### 归还槽位 / Release

```cpp
int ret = pool.release(slot);   // 归还到 free 池（WRITING 或 ERROR 状态）
```

---

## 📄 FrameSlot / 帧槽

```cpp
struct FrameSlot {
    SlotState state;                  // 状态机（见 Architecture）
    DmaImageView source;              // 源图像（外部借用或自有）
    DmaImageView canvas;              // 2248×1024 输出画布（带检测框）
    DetectionBatch detections;        // 检测结果（固定容量 1024）
    uint64_t frame_id = 0;            // 帧号（重排用）
    uint64_t timestamp_ns = 0;        // 时间戳
    int error_code = 0;               // 错误码（ERROR 状态时）
    // ... 内部字段
};
```

> 具体字段以 `detector_types.h` 为准。**核心使用点**：`slot->canvas`（输出画布 fd）+ `slot->detections`（检测结果）+ `slot->frame_id`（重排）。

---

## 📐 DmaImageView / DMA 图像视图

```cpp
struct DmaImageView {
    int fd = -1;                       // DMA-BUF fd
    void* data = nullptr;              // CPU 映射（可 nullptr）
    std::size_t bytes = 0;             // 字节数
    std::uint32_t width = 0;           // 像素宽
    std::uint32_t height = 0;          // 像素高
    std::uint32_t width_stride = 0;    // 行 stride（像素）
    std::uint32_t height_stride = 0;   // 高度 stride
    PixelFormat format = PixelFormat::kBgr888;
};
```

---

## ⚙️ PipelineConfig / 配置

```cpp
struct PipelineConfig {
    InputLayout input_layout = InputLayout::kPackedStrips;  // packed / legacy
    std::uint32_t source_width = 2248;
    std::uint32_t source_height = 330;
    std::uint32_t canvas_width = 2248;
    std::uint32_t canvas_height = 1024;
    std::array<PackedStripSpec, 3> packed_strips;  // y = 0/347/694, guard 17
    float confidence_threshold = ...;
    float nms_threshold = ...;
    std::uint32_t frame_slot_count = 6;
    std::uint32_t worker_count = 6;    // ≤ kMaxWorkerCount
    // ...
    ConfigError validate() const;      // 启动前校验
};
```

**校验**：`start()` 内部调用 `config.validate()`，几何约束不满足会拒绝启动。

---

## 🧪 测试程序 / Test Programs

| 程序 | 作用 | 参数 |
|---|---|---|
| `model_probe` | 打印模型张量 | `MODEL.rknn` |
| `make_test_video` | 生成测试视频 | `SRC_IMG OUT_VIDEO FRAMES FPS CODEC LOSSLESS` |
| `video_demo` | 完整演示 | `MODEL INPUT OUTPUT FRAMES CODEC SCALE REPORT [packed\|legacy] [workers]` |
| `single_tile_test` | 零拷贝一致性 | `MODEL INPUT ARTIFACT_DIR`（要求 raw_max_qdiff=0） |
| `three_core_test` | 三核并行验证 | `MODEL INPUT FRAMES REPORT` |
| `external_dma_test` | 外部 DMA 契约 | `MODEL INPUT` |

---

**上一页**：[7. 常见问题](FAQ-and-Troubleshooting) | **回首页**：[Home](Home)
