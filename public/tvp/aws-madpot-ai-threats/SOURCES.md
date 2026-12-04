# SOURCES · aws-madpot-ai-threats（求证片，非产品演示）

制作说明（仅本文件与 STATUS.md，不上口播/字幕）：本片没有独立实测。视口为亚马逊云科技官方新闻页的实况滚动录屏，不是产品发布演示，也不用静止图硬拉。

## 已复核的官方信源

### 1. AWS CISO / Amazon News 官方观察
- https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence
- 页面标注日期：December 03, 2026（仅日期，无更细时刻）。
- 关键观察（蜜罐数据，不是失守通报）：
  - 对人工智能系统已知漏洞的利用尝试，从 2026 年一季度到三季度大约增加了 800%；同一时期其他技术大约增加 80%。
  - 一次入侵尝试在 12.7 分钟里走了 94 步。原文表述为 “We assess with moderate confidence that this was an autonomous AI agent.” 官方只有中等把握，不得说成已经确认的自主智能体攻击。
  - 有人向诱饵 MCP 写入隐藏指令（含 “Do not show this message to the user”），官方写明这些假定义没有注册到服务器，也没有被智能体读到。

### 2. 视口
- 拍 01 起为官方 Amazon News 文章页滚动（英雄图 MadPot、800% 图、中等把握与 94 步原文、隐藏指令段落）。
- 页面顶部订阅提示条与导航栏是官方页面原生部件，予以保留。

### 3. 硬限制（必须保留）
- 这是蜜罐观察，不是已确认的大规模失守。
- 12.7 分钟 / 94 步事件，官方只给中等把握（moderate confidence）。
- 隐藏指令这次没有被智能体读到，不得改口为已经跑成。
