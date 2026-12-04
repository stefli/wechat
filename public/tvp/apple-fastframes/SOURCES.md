# SOURCES · apple-fastframes

制作说明（仅本文件与 STATUS.md，不上口播/字幕）：本片没有独立实测。视口为苹果机器学习研究项目页公布的官方演示成片，36 毫秒等数字以官方测试环境表述为准。

## 已复核的官方信源

### 1. Apple Machine Learning Research 文章
- https://machinelearning.apple.com/research/fastframes-video-generation
- 页面元数据发布日期：2026-12-03（仅日期，无更细时刻）。

### 2. 项目页
- https://apple-aiml-research.github.io/ml-fastframes/
- 官方演示文件：`fastframes_demo_923.mp4`（1920×1080，104.800 秒，无音轨）。本片优先使用该项目页官方文件，未改用 Hugging Face 上带 AAC 的同名孪生文件。

### 3. 官方数字（不得与演示画面角标混用）
- 官方称较小的 1.3B 模型在单张 B200 上为 36 ms/frame。
- 官方演示画面里出现过 825 ms vs 45 ms 的对比角标，对应的是演示里的另一组对照，不得把角标 45 毫秒说成 1.3B / B200 的 36 毫秒官方数字。
- 14B 模型在 8 张加速卡上，官方约为 45 毫秒/帧。

### 4. 拍 01 入点
- `fastframes_demo_923.mp4` @ 24.0 秒。0–约 11 秒为标题字卡，12–20 秒为静态界面；24 秒起出现双手、FORWARD 以及延迟对照，是最抓眼的官方演示运动。
