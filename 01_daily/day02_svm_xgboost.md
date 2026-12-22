---
title: "Day 02：Grounding 全链路故事线还原（单/多目标 BBox、Pointing、Counting）"
type: daily_task
day: 2
week: 1
phase: "第一周：恢复项目事实与工程热身"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj2_grounding_pipeline]]"
tags:
  - week1
  - daily_task
  - cr01_fused
---

# 📅 Day 02：Grounding 全链路故事线还原（单/多目标 BBox、Pointing、Counting）

**导航**：👈 上一天 [[day01_ml_adamw|Day 01]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day03_kmeans_fasttext|Day 03]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 拿一张公开图片，完整口述并画出从原图筛选、合成、检查到交付的全链路，写出单框、多框、点定位、计数四类标准样本 JSON。
- [ ] 用两种分辨率实测坐标缩放往返误差；明确空心物体 Pointing 落点判据、重复框与计数去重规则。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】损失如何改变权重：令 $y=wx$、$L=(y-t)^2/2$，代入 $x=2,w=1,t=4$ 手算梯度 $-4$，学习率 $0.1$ 更新后 $w=1.4$、损失从 $2$ 降至 $0.72$，并用 PyTorch `autograd` 核对。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] Python 工程手撕：手写向量化 `box_iou` + 坐标归一化/反归一化单元测试（双指针题选做）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [63] 🔥 重点精读｜*Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection*
- **出处与编号**：`Shilong Liu et al., ECCV 2024 | arXiv:2303.05499`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：理解 `RAM/VLM 提取图中标签词 -> Grounding DINO 开放集检出框 -> VLM 精细指代描述与双向校验` 这一工业界最经典的自动化 Grounding 数据生产黄金组合！

### [65] 📖 限时速读｜*Shikra & Ferret: Refer and Ground Anything Anywhere at Any Granularity*
- **出处与编号**：`Chen et al. (arXiv:2306.15195) / You et al., Apple & Columbia, ICLR 2024 (arXiv:2310.07704)`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点学习它们是如何利用开源场景图/检测数据集通过 LLM 改写合成多轮带框对话，并专门构造反事实负样本抑制定位幻觉的。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 02 学完了，把今天的问题和答案归档到 `01_daily/day02_svm_xgboost.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
