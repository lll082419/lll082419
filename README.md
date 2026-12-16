# yolo小白

**端侧计算机视觉与高效推理**

我研究如何在手机和嵌入式设备上，让目标检测器在有限的计算与内存预算下，仍能识别小目标并准确定位。贯穿我工作的一个问题是：**当模型变小后，哪些计算真正变快了，哪些目标更容易被漏检？**

I study efficient object detection on mobile and embedded devices, with a focus on preserving localization accuracy under compression and measuring latency on real hardware.

[个人网站 · Portfolio](https://lll082419.github.io/)　/　[输入分辨率交互演示](https://lll082419.github.io/#resolution)

## 研究方向 · Research interests

### 01　检测器压缩与定位精度

通道剪枝会改变检测头的特征表达。我关注缩窄 YOLO 回归分支后，边界框预测如何变化，以及教师模型提供的边界框回归分布能否帮助轻量模型恢复定位精度。评估时对照 mAP50 与 mAP50–95，观察更严格的定位要求如何影响压缩前后的精度差异。

### 02　面向硬件的量化与推理优化

权重占用更少空间，推理一定更快吗？我在 Android 设备上比较 FP32、FP16、8 位权重量化和混合精度配置，结合算子耗时分析，定位制约推理速度的计算环节。在相同输入和线程配置下，同时记录模型体积、峰值内存与 P50 / P95 延迟。

### 03　航拍与嵌入式场景中的小目标检测

在 VisDrone 航拍图像中，整图缩放可能让远处的行人和车辆只剩几个像素。我比较高分辨率特征层（P2）与切片推理（SAHI），分析小目标召回率的变化，以及切片重叠、跨片去重带来的额外开销。

## 项目选摘 · Selected work

| 项目 | 实验与实现 |
| :--- | :--- |
| **YOLO11n · 四类小物块识别** | 将同一组权重导出为不同输入尺寸的 MNN 模型，在 Android 真机上比较检测精度、前向延迟和输出稳定性。 |
| **YOLOv8 · VisDrone 航拍检测** | 对比整图与切片检测，检查密集目标的漏检和切片边缘的重复框。 |
| **嵌入式视觉部署** | 在 Orange Pi 和 MaixCAM 上实现相机采集与目标检测，检查图像预处理、模型输出解码和坐标映射。 |
| **应急物资调度系统** | 用 C++ 实现道路图搜索和任务优先队列，通过 JNI 接入 Java 地图界面。 |

## 实验方法 · Evaluation

我关注**模型前向耗时**和**相机到检测结果的端到端延迟**之间的差距。对比推理后端时固定权重与输入，先检查输出数值是否有效，再比较精度和速度。对比训练方法时使用多个随机种子，分别记录验证集上的配置选择和独立测试集上的表现。

**训练与分析**　Python · PyTorch · Ultralytics　  
**模型转换与推理**　ONNX Runtime · MNN · NCNN · RKNN　  
**设备与应用**　C++ · Android NDK · JNI · OpenCV

[![Followers](https://img.shields.io/github/followers/lll082419?label=Followers&style=flat&color=006d63)](https://github.com/lll082419?tab=followers)　[![Website updates](https://img.shields.io/github/last-commit/lll082419/lll082419.github.io?label=Portfolio%20updated&color=006d63)](https://github.com/lll082419/lll082419.github.io/commits/main/)

