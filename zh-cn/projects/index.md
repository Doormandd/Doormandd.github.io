# 项目


## 阿拉伯板块重建（20–490 Ma）

重建阿拉伯板块 20–490 Ma 共 15 个时间切片：每个切片用 ArcGIS Pro 绘制原型盆地分布、古板块格局与岩相古地理，图框范围按地质年代统一规范，可直接跨切片对比。整套图追踪阿拉伯从冈瓦纳边缘克拉通台地、被动陆缘与深水沉积，到阿拉伯–欧亚汇聚的演化，是课题组智能地震解译与深水沉积研究的基础框架。*（进行中，图集后续补充。）*

- **技术栈**: ArcGIS Pro、板块重建、原型盆地分析、岩相古地理

## 无人机实时目标跟踪系统

基于 YOLO 检测 + DeepOCSORT 跟踪 + WebSocket 推流的无人机视频多车辆实时跟踪系统，带交互式 Web 界面，融合 ReID 特征保持目标身份一致性。

- **技术栈**: YOLO、DeepOCSORT (BoxMOT)、OSNet ReID、WebSocket、VisDrone 数据集
- [[详情]](/zh-cn/posts/yolo-deepsort-hunyuan3d-drone-tracking/) · [[GitHub]](https://github.com/Doormandd/Yolo-DeepSORT-Hunyuan3D)

## 安全帽智能检测系统

面向工业场景的深度学习安全帽实时检测系统，覆盖数据集构建与校验、模型训练（YOLOv8/YOLOv26）到部署的完整流程。

![安全帽检测](/images/safety-helmet-yolo/02-construction-site.png)

- **技术栈**: YOLOv8、PyTorch、数据集工程、ONNX 部署
- [[详情]](/zh-cn/posts/safety-helmet-yolo-detection/) · [[在线演示]](/demo/safety-helmet-yolo/) · [[GitHub]](https://github.com/Doormandd/safety-helmet-yolo)

## 无人机区域覆盖航线规划工具

基于 CesiumJS 的 Web 工具，为无人机摄影测量规划区域全覆盖航线：绘制测区、配置相机与重叠度参数，生成裁剪后的往复式航线。

- **技术栈**: CesiumJS、JavaScript、计算几何
- [[详情]](/zh-cn/posts/ara-coverage-flight-path/) · [[在线演示]](/demo/ara-flight-planner/) · [[GitHub]](https://github.com/Doormandd/Ara_Coverage_Flight_Path)

## 无人机视频配准与分析

无人机视频分析管线：光流运动估计、基于单应性变换的帧间配准与拼接，实现无人机视频与地理参考的对齐。

![无人机视频分析](/images/smart-one-piece/01-reference-image.png)

- **技术栈**: OpenCV、光流、单应性估计、Python
- [[详情]](/zh-cn/posts/smart-one-piece-video-analysis/) · [[GitHub]](https://github.com/Doormandd/Smart-One-Piece-Video-Analysis)

## 车载手机支架检测

基于 YOLOv8 的车内手机支架使用检测器，使用自建数据集训练，完成训练曲线、混淆矩阵、PR 曲线等完整评估。

![手机支架检测](/images/yolov8-project/05-sample-image.jpg)

- **技术栈**: YOLOv8、自建数据集、模型评估
- [[详情]](/zh-cn/posts/yolov8-phone-holder-detection/) · [[GitHub]](https://github.com/Doormandd/YOLOv8-Phone-Holder-Detection)

