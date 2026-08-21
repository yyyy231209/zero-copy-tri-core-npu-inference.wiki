# RK3588 三核 NPU 隧道裂缝检测

这个模块接在全景拼接之后：输入是 2248×330 BGR DMA-BUF，输出是带检测框的 2248×1024 BGR 画布。中间用 PackedStrips 把三个条带装进一次 1024×1024 推理，三组 NPU worker 并行处理不同帧；RGA 负责清画布、复制、打包和绘框。从上游 fd 到检测画布的像素路径不经过 CPU 图像拷贝。

## 为什么要把三个条带合成一次推理

隧道全景图是 2248×330 的细长条，而 NPU 输入需要正方形。传统做法把全景切成 3 个条带各推理一次（每帧 3 次 RKNN 调用）；PackedStrips 把 3 个条带垂直打包进 1 个 1024×1024 输入（条带间 17 行 guard band 隔离），每帧只推理 1 次。300 帧 FFV1 无损回归实测：Legacy 流式吞吐 10.7~10.8 FPS，Packed 30.82 FPS（含文件封装 29.12 FPS），提升约 2.9 倍，平均每 Worker 每帧 95.681 ms。零拷贝路径与传统基线路径的量化输出逐元素一致（`raw_max_qdiff=0`）。

## 基本结构

- `NpuPool`：线程池与槽管理。预分配 6 个 `FrameSlot`，维护 free/jobs/ready 三个队列；`submit_external()` 借用上游 DMA-BUF 并管理 release callback。
- 3 个长驻 Worker 线程分别绑定 `CORE_0/1/2`（`rknn_set_core_mask`），默认 6 个 Worker 两两共享三核。
- `RgaTiler`：RGA 清画布、打包 3 条带到 1024×1024、绘制检测框。
- `ModelAdapter`：YOLOv8 解码与后处理。换 P2 模型只改这一层，线程池、Worker、RGA、坐标映射都不动。
- 槽状态机：`FREE → FILLING → QUEUED → PROCESSING → READY → WRITING → FREE`，完成顺序乱序，按 `frame_id` 重排消费。

## 页面导航

- [快速开始](Quick-Start)：下载、依赖、编译、运行推理
- [硬件准备](Hardware-Setup)：RK3588 要求、上游全景接入方式
- [软件环境](Software-Setup)：RKNN Runtime、RGA、构建配置
- [模型指南](Model-Guide)：best.rknn 张量结构、model_probe 用法、换 P2 模型
- [架构详解](Architecture-Deep-Dive)：PackedStrips 原理、线程模型、槽状态机、DMA-BUF 生命周期
- [性能调优](Performance-Tuning)：实测数据的来由、瓶颈、可调参数
- [常见问题](FAQ-and-Troubleshooting)：编译、模型、运行、上游接入问题
- [API 参考](API-Reference)：`NpuPool` 接口、`submit_external` 契约、集成示例

## 相关项目

| 项目 | 关系 |
|---|---|
| [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch) | 上游：全景拼接，输出 2248×330 BGR DMA-BUF |
| [rockchip-linux/mpp](https://github.com/rockchip-linux/mpp) | 上游依赖：VPU 硬解码 |
| [airockchip/rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2) | 依赖：RKNN 模型转换与部署工具链 |

## 许可

MIT License，详见仓库根目录 `LICENSE`。

本仓库是下游消费者，输入来自全景项目。部署“全景 + 检测”链路时，需要同时部署两个仓库。
