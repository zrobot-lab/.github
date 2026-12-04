# zrobot-lab

ROS2 / 机器人视觉方向的工作仓库集合：深度相机驱动、感知与检测、决策、TensorRT 推理加速，按可复用的小项目拆成独立仓库。

## 仓库索引

| 仓库 | 说明 | 语言 |
| --- | --- | --- |
| [`D455-ros2`](https://github.com/zrobot-lab/D455-ros2) |  | Python |
| [`depth_image_subscriber`](https://github.com/zrobot-lab/depth_image_subscriber) | 深度图订阅节点（最小可用模板） | Python |
| [`d455_yolo_ros2`](https://github.com/zrobot-lab/d455_yolo_ros2) | 实现使用D455进行yolov5目标检测的同时测出距离的ros2包 | Python |
| [`vision_decision`](https://github.com/zrobot-lab/vision_decision) | ros2_vision | Python |
| [`R1_vision_v2`](https://github.com/zrobot-lab/R1_vision_v2) | 深度相机版（R1 视觉） | Python |
| [`tensorrtx_ros2`](https://github.com/zrobot-lab/tensorrtx_ros2) | 基于tensorrtx的yolov5 | C++ |
| [`msg_subscriber`](https://github.com/zrobot-lab/msg_subscriber) | 自定义消息订阅者 | — |

## 环境

- ROS2 Humble / Foxy（各仓 README 内有具体说明）
- 深度相机：Intel RealSense D455
- 推理：TensorRT + tensorrtx（YOLOv5）