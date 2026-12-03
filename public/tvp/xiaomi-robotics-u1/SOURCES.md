# SOURCES · 小米 Xiaomi-Robotics-U1

选题日期以官方页面为准。数字、能力与演示均来自官方，不是独立实测。本条制作说明只写在信源与制作记录，不入口播、不进画面字幕。

## 官方发布
- 项目页：https://robotics.xiaomi.com/xiaomi-robotics-u1.html
- GitHub：https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1 （仓库创建 2026-12-01T07:12:24Z）
- README News **[2026-12-02]**：技术报告、权重与推理/训练/服务代码发布。
- arXiv：2612.01730

## 官方演示（可下载 mp4，2026-12-03 核验，H264+AAC）
- 官方项目片：https://robot-static-resource.cnbj1.mi-fds.com/robot-static-resource/xiaomi-robotics-u1/video/robotics_u1.mp4 （50,772,658 B，162.863 s，1920×1080）

## 分镜入点
- 拍 01：30.0 s。TRANSFER 三联 Before/After，左/头/右相机同步改靠垫材质。不要用 0.0 s 或 3.0 s 片名卡。
- 拍 02：8.0 s。双臂在桌面上作业的身份镜头。
- 拍 03：36.0 s。REPLACE 三联，绿玻墙换成浅木色，多视角同步。
- 拍 04：56.0 s。自定义机器人、场景和臂姿，生成一致多视角。
- 拍 05：110.0 s。官方 OOD 数字卡：平均成功率 11.1% → 82.2%。
- 拍 06：140.0 s。真实机械臂 Fruit Packing，Base vs Aug w. Xiaomi-Robotics-U1。

## 口播事实（均来自官方，非本片实测）
- 2026 年 12 月 2 日开源；34B 纯自回归多视角生成/编辑；Apache-2.0。
- 五种编辑：transfer / replace / add / remove / move，作用到所有能看见该变化的视角。
- ScanAR：官方称单张 512×512 在一块 H20 上从 57.17 s 降到 4.37 s（约 13.1×）。口播取「大约快了 13 倍」。
- 用 U1 编辑示范对 XR-1 做后训练，五项双手任务平均 OOD 成功率 11.1% → 82.2%。
- 官方对照范围是五项实验室任务；换场景是否同样有效，以实际部署为准。

## 与目录差异
不是 MAGI-2 / MiniMax H3 视频生成片，也不是 HoloBrain「一个模型管多种身体」。本片是让已有机器人示范在换材质、换光线后仍可继续训练的多视角生成与编辑。
