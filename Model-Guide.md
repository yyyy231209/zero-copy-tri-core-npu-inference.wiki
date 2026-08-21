# 4. 模型指南 / Model Guide

> **目标**：理解示例模型的张量结构、学会换 P2 模型
> **工具**：`model_probe`（换模型前必跑）

---

## 🎯 示例模型 / Example Models

仓库 `models/` 提供两个模型：

| 文件 | 大小 | 说明 |
|---|---|---|
| `best.rknn` | 12.2 MB | **INT8 裂缝检测**（YOLOv8s-P2），默认示例 |
| `mix20_v8_hybrid_routeB.rknn` | 15.8 MB | P2 混合精度方案（验证用） |

> 模型来自你的训练产物（YOLOv8s 检测头 + Rockchip 优化导出），本仓库随附。

---

## 🔍 用 model_probe 看真实张量 / Probe the Model

```bash
./build/model_probe models/best.rknn
```

### 关键输出解读 / Key Output

```
=== INPUT ===
name: images
dims: 1 × 1024 × 1024 × 3
fmt:  NHWC
type: INT8
zp:   -128
scale: 0.003921568859   (= 1/255)

=== OUTPUT (9 个) ===
output[0]: 1×64×128×128    ← P3 head bbox
output[1]: 1×64×128×128    ← P3 head score
output[2]: 1×1×128×128     ← P3 head ReduceSum
output[3]: 1×64×64×64      ← P4 head bbox
...（P4/P5 同理）
```

### 张量结构解读 / Tensor Semantics

| 项 | 值 | 说明 |
|---|---|---|
| 输入 | **1×1024×1024×3 NHWC INT8** | 打包后的 RGB 图（3 条带垂直拼装） |
| 量化 | zp=-128, scale=1/255 | 标准 INT8 AFFINE 量化 |
| 输出 | **9 个**（3 组 × 3 个） | P3/P4/P5 三个检测头 |
| 每组 | bbox + score + ReduceSum | YOLOv8 优化导出格式 |
| 网格 | 128/64/32（stride 8/16/32） | 对应 P3/P4/P5 |

**注意**：当前模型输入是 **1024×1024**（Packed 打包后尺寸），**不是** 2248×330 或 330 高的条带——这就是 PackedStrips 的核心：3 个条带打包成一个正方形输入。

---

## 🔄 换 P2 模型 / Swapping to P2 Model

### 模型替换清单 / Replacement Checklist

1. **保留旧模型**：记录旧模型 SHA256，新模型放新路径（不覆盖）

```bash
sha256sum models/best.rknn
```

2. **探测新模型**：确认输入/输出结构

```bash
./build/model_probe NEW_MODEL.rknn
```

3. **确认输入**仍为 `1×1024×1024×3 NHWC`，记录类型/量化参数/全部输出 attrs

4. **适配器自动识别**：按运行时网格、通道、张量名称自动识别 bbox/score/ReduceSum；P2 通常新增 `256×256/stride=4` 一组，但以实际 attrs 为准

5. **跑零拷贝一致性测试**：

```bash
./build/single_tile_test NEW_MODEL.rknn <输入图> <artifacts目录>
# 例：./build/single_tile_test NEW_MODEL.rknn input/panorama_source.jpg /tmp/artifacts
# 要求 raw_max_qdiff=0（DMA 绑定路径 vs 传统基线逐元素一致）
```

6. **跑回归**：

```bash
ctest --test-dir build --output-on-failure    # 纯逻辑
./build/global_postprocess_test               # 映射+NMS
./build/rga_draw_test                         # RGA 绘制
./build/external_dma_test NEW_MODEL.rknn input/panorama_source.jpg
```

7. **300 帧正式视频 ×3 遍**，比较：帧数/检测数/坐标摘要/输出哈希/RSS/fd/线程数/吞吐

8. **视觉验收**：首帧、接缝区域、最终视频传回 PC，检查漏检/误检/框偏移/跨 tile 重复框

### 需要改什么？/ What Needs to Change?

| 组件 | 需要改？ |
|---|---|
| `NpuPool`（线程池/槽管理） | ❌ 不改 |
| 三核 Worker | ❌ 不改 |
| RGA 画布/打包 | ❌ 不改（输入尺寸不变） |
| 坐标映射/视频重排 | ❌ 不改 |
| `PipelineConfig` | ⚠️ 可能调（阈值等） |
| **`ModelAdapter`** | ✅ 主要改动（head 描述/后处理配置） |

> **⚠️ 如果新模型输入尺寸变了**（如 640×640），Packed 打包和 RGA 画布也要跟着改——目前设计针对 1024×1024 输入优化。

---

## ❓ 常见模型问题 / Model FAQ

### Q: 换模型后检测全是乱框

**排查**：
1. `model_probe` 确认输出结构是否一致（head 数量/通道）
2. 检查输入格式（NHWC vs NCHW）、量化参数
3. 检查模型是否 Rockchip YOLOv8 优化导出格式（`--export-rknn` 的检测头输出）

### Q: 换模型后性能变化大

P2 模型 head 更多（4 组 vs 3 组），推理时间会增加。重新跑 `video_demo` 300 帧 benchmark，不要沿用旧数据。

### Q: 模型输入不是 1024×1024 怎么办

本项目为 1024×1024 输入设计。若新模型尺寸不同：
- 方案 A：重新训练/导出为 1024×1024 输入
- 方案 B：改 `PipelineConfig` + `RgaTiler` 的打包逻辑（工作量较大）

---

**上一页**：[3. 软件环境](Software-Setup) | **下一页**：[5. 架构详解](Architecture-Deep-Dive)
