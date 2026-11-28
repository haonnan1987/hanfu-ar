# 汉服角色 AR

原创 AI 角色的高斯泼溅（3D Gaussian Splatting）网页 AR 演示。

- Android Chrome：WebXR 真实地面追踪，可以绕着角色走动
- iPhone / 其他手机：相机 AR（后置摄像头 + 陀螺仪）

制作流程：Seedream 5.5 生成正面图 → MiniMax H3 首尾同帧 360° 环绕视频 → BiRefNet 抠图 → COLMAP 求位姿 → Brush 训练 → Spark 渲染。
