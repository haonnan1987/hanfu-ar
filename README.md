# 汉服角色 AR

原创 AI 角色的高斯泼溅（3D Gaussian Splatting）网页 AR 演示：https://haonnan1987.github.io/hanfu-ar/

| 模式 | 设备 | 说明 |
|---|---|---|
| SLAM AR | iPhone Safari / Android Chrome | 浏览器内视觉 SLAM（8th Wall 引擎），识别地面、跟踪位置，可以绕着角色走 |
| 原生 AR | Android Chrome | WebXR + ARCore |
| 陀螺仪 AR | 所有手机 | 后置摄像头 + 陀螺仪，只跟踪朝向 |

制作流程（当前版本 `hanfu.ply`）：Seedream 5.5 生成正面图 → 做成静止视频 → [4DAnyone](https://github.com/ant-research/4DAnyone) 生成 48 个同步机位（3 个高度 × 16 个角度）→ BiRefNet 抠图 → [ComfyUI-SplatKit](https://github.com/mickmumpitz/ComfyUI-SplatKit)（gsplat）训练 → Spark 渲染。流程参考 [mono-4dgs](https://github.com/itsmetamike/mono-4dgs)。

上一版 `hanfu_v1.ply`（Seedream 5.5 → MiniMax H3 首尾同帧 360° 环绕视频 → BiRefNet 抠图 → COLMAP 求位姿 → Brush 训练），可用 `?src=hanfu_v1.ply` 查看。

## 第三方组件

- SLAM AR 使用 8th Wall XR Engine（`@8thwall/engine-binary`，页面运行时从 jsDelivr 加载，未修改）。
  This product includes the XR Engine software developed by Niantic Spatial, Inc.
  Copyright © 2026 Niantic Spatial, Inc. All rights reserved.
  License: https://github.com/8thwall/engine/blob/main/LICENSE
- 4DAnyone 推理用到 SMPL-X 人体模型（仅限非商业研究用途，本仓库不包含该模型文件）。
- 渲染：[Spark](https://github.com/sparkjsdev/spark)、[three.js](https://threejs.org/)
