# ML 系统设计学习笔记仓库

这是 ByteByteGo《Machine Learning System Design Interview》（Ali Aminian & Alex Xu）的中文学习笔记仓库，也用来做模拟面试练习。

## 结构

- notes/00 ML 系统设计横向对比.md：贯穿 10 道题的横向对比表和通用模式
- notes/01 Introduction and Overview.md：方法论总览（需求澄清、问题定义、模型、loss、数据、评估、服务、监控）
- notes/02 ~ 11：每章一道题，一个文件
- notes/ML 系统设计模拟面试题单.md：书外的模拟面试题、题眼和练习顺序
- .claude/skills/ml-system-design-notes/SKILL.md：写笔记和模拟面试的完整方法论

## 命名

新笔记文件名用"两位编号 + 英文章节名"，例如 `12 Fraud Detection.md`；书外题目可以沿用题单编号（如 `R1 Short Video Recommendation.md`）。

## 工作方式

- 写新章节笔记、改写已有笔记、做横向对比或模拟面试时，先用 ml-system-design-notes 这个 skill，严格按里面的章节模板和质量自查执行。
- 写新笔记前先读 notes/02 Visual Search System.md 作为风格范本，读 notes/00 了解已有结论，避免前后矛盾。
- 修改已有笔记时做定点修改，不要整篇重写。

## 风格底线

- 中文书写，核心术语写成"中文（English）"。
- 不用 Markdown 粗体、emoji、分隔线。
- 个人学习笔记口吻：不写"本章将会""你需要"之类的旁白或面向读者的话；节与节之间有过渡句。
- 重公式，不写代码和 shape 示例。
