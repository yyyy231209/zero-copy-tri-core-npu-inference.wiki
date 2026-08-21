# 性能数据与调参边界

本页数据来自 RK3588 板上的 300 帧 FFV1 回归，只用于解释这组模型、Runtime 与输入配置下的瓶颈。30.82 FPS 不是对其他板卡、模型或散热条件的承诺。

## 这组测试测到了什么

| 指标 | Legacy（每帧 3 次推理） | **Packed（每帧 1 次推理）** |
|---|---|---|
| 300 帧流式吞吐 | **10.7~10.8 FPS** | **30.82 FPS** |
| 含文件封装 | — | 29.12 FPS |
| 平均 Worker 每帧 | — | 95.681 ms |
| 提升 | — | **~2.9×** |

### 单帧耗时是怎样构成的

```text
Packed 模式单帧（6 Worker 共享 3 核时）：
┌────────────────────────────────────────────┐
│ RGA 打包（复制 canvas + 3 条带）  ~1-2 ms   │
│ RKNN 推理（1024×1024 INT8）      ~85-95 ms  │ ← 绝对大头
│ CPU 解码 + 映射 + NMS             ~1-2 ms   │
└────────────────────────────────────────────┘
```

> **解读**：推理本身 ~90ms，**三核并行**让 3 个 Worker 同时跑不同帧 → 有效吞吐 ≈ 3 帧/90ms ≈ 33 FPS 上限，实测 30.82 FPS（含 RGA/同步开销）。

---

## 时间主要花在哪里

### 为什么 Packed 比 Legacy 快 2.9 倍？

| 因素 | Legacy | Packed |
|---|---|---|
| 每帧推理次数 | 3 | **1** |
| NPU 有效负载 | 3×1024×330（78% 是重复计算？） | 1024×1024（3 条带满载） |
| 每帧推理总时间 | ~270ms | ~90ms |
| 理论吞吐（3 核） | ~11 FPS | ~33 FPS |

### 为什么不是精确 3 倍？

- 打包图比 3 个条带多了 guard band（1024×1024 vs 3×1024×330=990 行 → 约 3.4% 开销）
- RGA 打包、同步、后处理等固定开销
- 6 Worker 共享 3 核的调度开销

### 当前瓶颈在哪？

在这次回归中，RKNN 推理约为 90 ms/帧，占比最高；三核并行后的 30.82 FPS 接近按该耗时估算的 33 FPS 上限。换模型或 Runtime 后，这个判断需要重新测量。

---

## 可以实际调整的参数

### Worker 数量

```bash
# 三 Worker 约束部署（每核 1 个）
./build/video_demo models/best.rknn \
  input/panorama_300f_30fps_ffv1.mkv \
  output/out_3w.mp4 300 avc1 0.25 report.txt packed 3

# 默认 6 Worker（每核 2 个，推荐）
./build/video_demo models/best.rknn \
  input/panorama_300f_30fps_ffv1.mkv \
  output/out_6w.mp4 300 avc1 0.25 report.txt packed
```

| Worker 数 | 特点 |
|---|---|
| 3 | 内存少（3 个 context），核心利用率可能略低 |
| **6（默认）** | 重叠等待期，吞吐更高；内存 ~2× |

### 模型量化

| 模型 | 精度 | 推理时间 |
|---|---|---|
| INT8（best.rknn） | 量化 | **最快**（当前） |
| FP16 | 更高精度 | 更慢（~1.5-2×） |
| INT8 + SRAM 复用 | Rockchip 优化 | 可能更快（见 artifacts 的 scheme 测试） |

> 仓库 `tests/artifacts/scheme_*` 记录了多种方案对比（mix20/mix50 × INT8/FP16/SRAM），部署时参考。

### 后处理参数

- 当前 CPU 只做解码 + NMS（推理不在 CPU）
- 若 CPU 成为瓶颈：检查 `DetectionBatch` 容量、NMS 复杂度
- 阈值调高可减少候选框 → NMS 更快

### CPU 亲和性

RK3588 是 4×A76 + 4×A55：

```bash
# 把后处理/Writer 绑到大核
taskset -c 0-3 ./build/video_demo ...
```

Worker 线程主要等 NPU，绑核收益有限；后处理和 RGA 打包绑大核有帮助。

---

## 复测时记录哪些指标

### NPU 负载与频率

```bash
# NPU 使用率（RK3588）
cat /sys/kernel/debug/rknpu/load        # 3 核负载（如 0.3 0.3 0.3）
cat /sys/class/devfreq/fdab0000.npu/cur_freq   # NPU 频率
```

### CPU/内存

```bash
top -H          # 线程级 CPU
free -h         # 内存（6 context 常驻）
cat /proc/<pid>/status | grep VmRSS
```

### 帧率与耗时

```bash
# video_demo 的 report 文件包含：
#   fps=30.824984        ← 流式吞吐
#   fps=29.120922        ← 含文件封装
#   average_worker_ms=95.681
cat tests/artifacts/video/formal_300.txt
```

### 核心负载验证

```bash
# 三核并行测试：3 帧同时处理
./build/three_core_test models/best.rknn input/panorama_source.jpg 10 report.txt
```

---

## 吞吐与常驻资源的取舍

| 配置 | 吞吐 | 内存 | 场景 |
|---|---|---|---|
| Packed + 6 Worker（默认） | **30.82 FPS** | ~300-500MB | 标准部署 |
| Packed + 3 Worker | ~28-30 FPS | 更少 | 内存受限 |
| Legacy + 6 Worker | 10.7-10.8 FPS | 同 | 不推荐（除非调试） |

---

## 用测试目标约束改动

| 目标 | 手段 | 预期 |
|---|---|---|
| 在本次回归中达到 30 FPS | 保持本次默认配置并复跑同一输入 | 本次记录为 30.82 FPS |
| 接近按本次耗时估算的 33 FPS 上限 | 先复测 RGA、同步与推理耗时，再评估打包开销 | 结果取决于模型、频率与 Runtime |
| 更低内存 | 3 Worker | ~30 FPS |
| 更高精度 | FP16 模型 | 吞吐下降，精度提升 |
| 实时性（延迟） | 减少 Worker 队列深度 | 吞吐略降，延迟降低 |

---

**上一页**：[5. 架构详解](Architecture-Deep-Dive) | **下一页**：[7. 常见问题](FAQ-and-Troubleshooting)
