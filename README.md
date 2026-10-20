# ML System Design Interview 学习笔记

ByteByteGo《Machine Learning System Design Interview》的中文学习笔记，按"问题驱动的因果链"组织：每章先澄清场景，再用四层指标（北极星、ML 目标、在线、护栏）定义问题，然后依次讲核心思路、模型、loss、数据、评估、服务。

## 目录

| 文件 | 内容 |
| --- | --- |
| notes/00 ML 系统设计横向对比.md | 10 道题的横向对比与通用模式 |
| notes/01 Introduction and Overview.md | 方法论总览 |
| notes/02 Visual Search System.md | 以图搜图 |
| notes/03 Google Street View Blurring System.md | 街景人脸与车牌模糊 |
| notes/04 YouTube Video Search.md | 文字搜视频 |
| notes/05 Harmful Content Detection.md | 有害内容检测 |
| notes/06 Video Recommendation System.md | 视频推荐 |
| notes/07 Event Recommendation System.md | 活动推荐 |
| notes/08 Ad Click Prediction on Social Platforms.md | 广告点击率预测 |
| notes/09 Similar Listings on Vacation Rental Platforms.md | 相似房源 |
| notes/10 Personalized News Feed.md | 个性化信息流 |
| notes/11 People You May Know.md | 你可能认识的人 |
| notes/ML 系统设计模拟面试题单.md | 模拟面试题单 |

## 在 Claude 中复用

- Claude Code：在仓库根目录打开即可，CLAUDE.md 会自动加载，`.claude/skills/ml-system-design-notes/` 会作为项目 skill 生效。可以直接说"按这套方法写 12 Fraud Detection"或"用题单里的 R1 模拟面试"。
- Claude 网页 / 桌面：把 SKILL.md 保存为个人 skill，或在新对话里附上 SKILL.md 和一篇范本笔记（推荐 02）。
