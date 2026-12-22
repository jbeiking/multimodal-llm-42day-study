---
title: "Day 15：数据清单 Schema、流式 JSONL 读取与坏行隔离"
type: daily_task
day: 15
week: 3
phase: "第三周：打造可重跑的多模态数据工程流水线"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj1_relics_9_to_32]]"
tags:
  - week3
  - daily_task
  - cr01_fused
---

# 📅 Day 15：数据清单 Schema、流式 JSONL 读取与坏行隔离

**导航**：👈 上一天 [[day14_week2_mini_qwen|Day 14]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day16_wsd_annealing_olmo2|Day 16]]  
**关联简历项目**：[[proj1_relics_9_to_32|🏺 项目1：世界知识·文物专项（9% → 32%）]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **FineWeb** (`#66`) Section 2 清洗与先导消融设计，速读 **fastText** (`#08`) 了解百亿级语料第一道高速分类过滤。
- [ ] 基于公开许可数据集建立标准化样本清单（定义 `sample_id`、`source`、`version`、`split`、`image_path`、`meta`），实现内存恒定的流式 JSONL 读取器与坏行/破损图隔离死信队列（Dead-Letter Queue）。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：1 道字符串/前缀和题。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [66] 🔥 重点精读｜*The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale*
- **出处与编号**：`Guilherme Penedo et al., HuggingFace, NeurIPS 2024 | arXiv:2406.17557`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点精读 Section 2 (Ablation Setup) 与全局去重陷阱发现（为什么有的时候过度去重反而掉点？因为把高质量语料也删稀了，需要配合质量分级上采样！）。

### [08] 📖 限时速读｜*Bag of Tricks for Efficient Text Classification (fastText)*
- **出处与编号**：`Joulin et al., EACL 2017 | arXiv:1607.01759`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：理解字符级/词级 N-gram Hash + 层次 Softmax 为何能在单核 CPU 上每秒分类数万文档。思考题：在多模态领域专项（如文物/科学知识）挖掘中，如何先用大模型标注 5 万条种子样本蒸馏一个 fastText 分类器去扫全量原始池？

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 15 学完了，把今天的问题和答案归档到 `01_daily/day15_llama3_qwen3_reports.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
