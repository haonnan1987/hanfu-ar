# 汉服角色 AR

原创 AI 角色的高斯泼溅（3D Gaussian Splatting）网页 AR 演示：https://haonnan1987.github.io/hanfu-ar/

| 模式 | 设备 | 说明 |
|---|---|---|
| SLAM AR | iPhone Safari / Android Chrome | 浏览器内视觉 SLAM（8th Wall 引擎），识别地面、跟踪位置，可以绕着角色走 |
| 原生 AR | Android Chrome | WebXR + ARCore |
| 陀螺仪 AR | 所有手机 | 后置摄像头 + 陀螺仪，只跟踪朝向 |

制作流程：Seedream 5.5 生成正面图 → MiniMax H3 首尾同帧 360° 环绕视频 → BiRefNet 抠图 → COLMAP 求位姿 → Brush 训练 → Spark 渲染。

## 第三方组件

- SLAM AR 使用 8th Wall XR Engine（`@8thwall/engine-binary`，页面运行时从 jsDelivr 加载，未修改）。
  This product includes the XR Engine software developed by Niantic Spatial, Inc.
  Copyright © 2026 Niantic Spatial, Inc. All rights reserved.
  License: https://github.com/8thwall/engine/blob/main/LICENSE
- 渲染：[Spark](https://github.com/sparkjsdev/spark)、[three.js](https://threejs.org/)
