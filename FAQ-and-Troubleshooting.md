# 7. 常见问题 / FAQ & Troubleshooting

> **目标**：把嵌入式工程师会踩的坑提前列出来
> **遇到这里没有的问题**：去仓库 Issues 提问

---

## 🧱 编译相关 / Build Issues

### Q: CMake 报 `RKNNRT_LIB not found`

**原因**：CMake 找不到 `librknnrt.so`。

**排查**：
```bash
# 1. 确认库存在
ldconfig -p | grep rknnrt

# 2. 若存在但 CMake 找不到，手动指定：
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DRKNNRT_LIBRARY=/path/to/librknnrt.so
```

### Q: CMake 报 `RGA_LIB not found`

**解决**：
```bash
# 确认 librga 已安装
ldconfig -p | grep rga
# 或源码编译（见 Software-Setup Step 3）
```

### Q: 编译报 `rknn_api.h: No such file`

**原因**：`third_party/rknn/include/` 缺失（clone 不完整）。

**解决**：
```bash
# 确认文件存在
ls third_party/rknn/include/rknn_api.h
# 或从 RKNN SDK 手动复制一份
```

### Q: 编译报 `fatal error: rga/im2d.h`

**解决**：
```bash
# 安装 librga 开发头
sudo apt-get install librga-dev
# 或源码编译（见 Software-Setup）
```

---

## 🧠 模型相关 / Model Issues

### Q: 换模型后 `model_probe` 输出与预期不符

**排查**：
1. 输入尺寸是否 1024×1024？（本项目按此设计）
2. 输出是否有 9 个张量（3 head × 3）？
3. 张量名称是否 bbox/score/ReduceSum？

**解决**：若结构不同，需改 `ModelAdapter`（见 [4. 模型指南](Model-Guide)）。

### Q: 推理结果全是 0 检测 / 乱框

**排查**：
1. 阈值是否合理（默认置信度阈值）
2. 输入图像是否正确打包（检查 strip 位置）
3. `single_tile_test` 是否 `raw_max_qdiff=0`（验证零拷贝路径）

### Q: `single_tile_test` 报 `raw_max_qdiff != 0`

**含义**：DMA 绑定路径与传统路径结果不一致。

**排查**：
1. DMA-BUF 同步问题（cache sync 缺失）
2. 输入内存被意外修改
3. RKNN 版本差异（换 runtime 后需重测）

---

## ▶️ 运行相关 / Runtime Issues

### Q: 启动即崩溃（segfault）

**排查**：
```bash
# 1. 模型可加载？
./build/model_probe models/best.rknn

# 2. gdb 定位
gdb ./build/video_demo
(gdb) run models/best.rknn input/panorama_300f_30fps_ffv1.mkv out.mp4 12 avc1 0.25 /tmp/r.txt packed
(gdb) bt
```

**常见原因**：模型路径错误、RGA 驱动未加载（`ls /dev/rga`）、dma-heap 不可用。

### Q: 内存持续增长（泄漏）

**排查**：
1. 每个 `acquire()` 是否配对 `release()`（或转移给下游）
2. release callback 是否真的被调用
3. 观察：`cat /proc/<pid>/status | grep VmRSS` 运行 1 小时

**本项目已通过稳定性验证**（300 帧回归 + 槽位测试），若你的场景增长，检查下游释放逻辑。

### Q: 输出帧率远低于 30 FPS

**排查顺序**：
```bash
# 1. 单 Worker 耗时（报告文件）
cat tests/artifacts/video/formal_300.txt
# average_worker_ms 应 ~95ms

# 2. NPU 负载
cat /sys/kernel/debug/rknpu/load
# 3 个核都应接近满载

# 3. 是否被降频（过热）
cat /sys/class/devfreq/fdab0000.npu/cur_freq
```

**可能原因**：
- 过热降频（加散热）
- 上游输入不够快（30 FPS 输入）
- 用了 3 Worker 而非 6

### Q: 上游全景接入后无输出

**排查**：
1. 上游是否满足**多槽池**要求（不能单缓冲）
2. `submit_external()` 返回值是否为 0
3. release callback 是否被触发（打印日志）

---

## 🔗 上游接入相关 / Upstream Integration

### Q: 上游是单缓冲输出，能接入吗？

**不能直接接入**。本模块异步处理中，上游若覆盖同一缓冲会破坏数据。

**解决**：
- 上游改为多槽池（≥6 槽）
- 或接入层做引用计数/拷贝（放弃零拷贝）

### Q: release callback 什么时候触发？

**RGA 同步复制完成后**（源 → canvas + 打包），**不等推理结束**。上游此时可安全复用原全景槽（本模块已用私有 canvas）。

### Q: 提交失败后怎么处理？

- `submit_external()` 返回非 0 → 所有权未转移，池已回收 FrameSlot
- 上游自己 release 该帧（或丢帧）
- 生产者在提交前主动丢帧：`pool.cancel(slot)`

---

## 🧪 测试相关 / Testing Issues

### Q: `ctest` 只跑 3 个测试？

**是的，正常**。硬件测试（RKNN/RGA 依赖）不注册进 ctest，需板端手动运行：

```bash
./build/geometry_test
./build/packed_geometry_test
./build/single_tile_test models/best.rknn input/panorama_source.jpg /tmp/artifacts
./build/rga_draw_test
./build/three_core_test models/best.rknn input/panorama_source.jpg 10 /tmp/r.txt
./build/external_dma_test models/best.rknn input/panorama_source.jpg
```

### Q: 能在 x86 PC 上编译运行吗？

**不能**。依赖 RK3588 的 RKNN Runtime/RGA 硬件。GitHub Actions 提供交叉语法检查（验证代码正确性）。

---

## 📞 提问模板 / Issue Template

```markdown
## 硬件环境
- 开发板：[型号]
- 内存：[大小]
- 上游全景模块：[是否接入]

## 软件环境
- 系统：[Debian 11 / Ubuntu 22.04]
- RKNN Runtime：[版本]
- RGA：[版本]
- 代码版本：[commit SHA]

## 问题描述
[现象 + 复现步骤 + 期望 vs 实际]

## 日志
[model_probe 输出 / 崩溃栈 / video_demo 报告]
```

---

**上一页**：[6. 性能调优](Performance-Tuning) | **下一页**：[8. API 参考](API-Reference)
