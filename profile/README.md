# zrobot-lab

ROS2 / 机器人视觉方向的工作仓库集合：深度相机驱动、感知与检测、决策、TensorRT 推理加速。按可复用的小项目拆成独立仓库，每个仓都能单独拉下来跑。

## 仓库索引

| 仓库 | 说明 | 语言 |
| --- | --- | --- |
| [`D455-ros2`](https://github.com/zrobot-lab/D455-ros2) | RealSense D455 的 ROS2 驱动封装 | Python |
| [`depth_image_subscriber`](https://github.com/zrobot-lab/depth_image_subscriber) | 深度图订阅节点（最小可跑模板） | Python |
| [`d455_yolo_ros2`](https://github.com/zrobot-lab/d455_yolo_ros2) | D455 + YOLOv5：检测的同时测出目标距离 | Python |
| [`vision_decision`](https://github.com/zrobot-lab/vision_decision) | 视觉决策节点：检测结果 → 决策输出 | Python |
| [`R1_vision_v2`](https://github.com/zrobot-lab/R1_vision_v2) | R1 视觉，深度相机版 | Python |
| [`tensorrtx_ros2`](https://github.com/zrobot-lab/tensorrtx_ros2) | 基于 tensorrtx 的 YOLOv5 TensorRT 加速 | C++ |
| [`msg_subscriber`](https://github.com/zrobot-lab/msg_subscriber) | ROS2 自定义消息订阅模板 | — |

## 环境

- ROS2 Humble / Foxy（各仓 README 内有具体说明）
- 深度相机：Intel RealSense D455
- 推理：TensorRT + tensorrtx（YOLOv5）

## 相关话题

各仓已统一打上 `robotics` / `ros2` 话题，可按话题检索。