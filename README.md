# yolo小白

**端侧计算机视觉与高效推理**

我在手机和嵌入式设备上研究 YOLO 目标检测。模型变小后，我关心两个问题：**真机上哪些计算变快了？哪些小目标更容易漏检？**

I study how compression affects localization accuracy and inference latency on mobile devices.

[个人网站](https://lll082419.github.io/) · [真机延迟分析器](https://lll082419.github.io/#latency) · [输入分辨率演示](https://lll082419.github.io/#resolution) · [实验记录模板](benchmark.md)

## 个人工作 · Selected work

| 研究问题 | 实验设计 |
| --- | --- |
| **小物块检测 · YOLO11n**　量化后能否稳定提速？ | 固定权重来源、输入尺寸与线程数，在 Android 上比较 MNN 模型的定位精度、峰值内存和 P95 前向延迟。 |
| **航拍检测 · VisDrone**　远处的行人为何漏检？ | 对比整图缩放、P2 高分辨率特征层和 SAHI 切片推理，检查密集区域漏检与切片边缘重复框。 |
| **检测器压缩**　缩窄回归分支会损失多少定位精度？ | 比较通道剪枝前后及加入回归分布蒸馏后的 mAP50 与 mAP50–95，分析严格 IoU 阈值下的精度变化。 |
| **嵌入式部署**　同一模型跨设备输出是否一致？ | 在 Orange Pi 和 MaixCAM 上逐步核对输入预处理、输出解码和坐标映射。 |

<details>
<summary>其他工程项目 · 应急物资调度系统</summary>

用 C++ 实现道路图搜索和任务优先队列，通过 JNI 接入 Java 地图界面。

</details>

## 开源工具导航 · Upstream projects

下表是我收藏的第三方开源项目。项目名链接到原作者仓库，右栏链接到我账号下的 Fork。

| 用途 | 上游项目 | 我的 Fork |
| --- | --- | --- |
| 检测训练与导出 | [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) | [ultralytics](https://github.com/lll082419/ultralytics) |
| 小目标切片推理 | [obss/sahi](https://github.com/obss/sahi) | [sahi](https://github.com/lll082419/sahi) |
| 结构化通道剪枝 | [VainF/Torch-Pruning](https://github.com/VainF/Torch-Pruning) | [Torch-Pruning](https://github.com/lll082419/Torch-Pruning) |
| 蒸馏与压缩实验 | [open-mmlab/mmrazor](https://github.com/open-mmlab/mmrazor) | [mmrazor](https://github.com/lll082419/mmrazor) |
| 量化与精度评估 | [openvinotoolkit/nncf](https://github.com/openvinotoolkit/nncf) | [nncf](https://github.com/lll082419/nncf) |
| 移动端推理 | [alibaba/MNN](https://github.com/alibaba/MNN) | [MNN](https://github.com/lll082419/MNN) |

更多上游资源：[NCNN](https://github.com/Tencent/ncnn) · [ONNX Runtime](https://github.com/microsoft/onnxruntime) · [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo) · [YOLOv10](https://github.com/THU-MIG/yolov10) · [MMYOLO](https://github.com/open-mmlab/mmyolo) · [RT-DETR](https://github.com/lyuwenyu/RT-DETR)

## 实验方法 · Evaluation

我关注**模型前向耗时**和**相机到检测结果的端到端延迟**之间的差距。对比推理后端时固定权重与输入，先检查输出数值是否有效，再比较精度和速度。对比训练方法时使用多个随机种子，分别记录验证集上的配置选择和独立测试集上的表现。

**训练与分析**　Python · PyTorch · Ultralytics　  
**模型转换与推理**　ONNX Runtime · MNN · NCNN · RKNN　  
**设备与应用**　C++ · Android NDK · JNI · OpenCV

[![Followers](https://img.shields.io/github/followers/lll082419?label=Followers&style=flat&color=006d63)](https://github.com/lll082419?tab=followers)　[![Website updates](https://img.shields.io/github/last-commit/lll082419/lll082419.github.io?label=Portfolio%20updated&color=006d63)](https://github.com/lll082419/lll082419.github.io/commits/main/)

