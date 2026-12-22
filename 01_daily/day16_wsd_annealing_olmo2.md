---
title: "Day 16：SQL 窗口函数去重、分层统计与 Data-Juicer 算子体系"
type: daily_task
day: 16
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

# 📅 Day 16：SQL 窗口函数去重、分层统计与 Data-Juicer 算子体系

**导航**：👈 上一天 [[day15_llama3_qwen3_reports|Day 15]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day17_sft_lima_lora|Day 17]]  
**关联简历项目**：[[proj1_relics_9_to_32|🏺 项目1：世界知识·文物专项（9% → 32%）]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **Data-Juicer 多模态算子与沙盒论文** (`#69`)，梳理画质、视觉复杂度与图文对齐算子库。
- [ ] **工程实操**：用 SQLite / DuckDB 写生产级 SQL：① 按 `source`、类别与复杂度分层统计通过率；② 用窗口函数 `ROW_NUMBER() OVER (PARTITION BY sample_id ORDER BY updated_at DESC, version DESC, record_id DESC)` 增加唯一记录 ID 作为确定性兜底排序键，并分别测试「先 `WHERE is_valid = 1` 取最新有效记录」与「先取最新再查是否撤回无效」两种业务语义！

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] 【全周期唯一 SQL 集中防突袭（60 分钟搞定 3 个模板）】① `GROUP BY + CASE WHEN` 分层通过率；② `ROW_NUMBER() OVER (PARTITION BY sample_id ORDER BY updated_at DESC, version DESC, record_id DESC)` 确定性去重（区分先过滤有效 vs 先取最新）；③ `LEFT JOIN ... WHERE b.sample_id IS NULL` 查漏标差集。其余天数不再重复刷 SQL！
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [69] 🔥 重点精读｜*Data-Juicer & Data-Juicer Sandbox: A One-Stop Multimodal Data Processing System*
- **出处与编号**：`Daoyuan Chen et al., Alibaba ModelScope (arXiv:2309.02033 & arXiv:2407.11784)`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点看其 **Data-Model Co-design Sandbox**（小模型沙盒探针测数据算子收益 → 锁定最优清洗与合成流水线 → 放大生产喂给主力大模型）——与你在原团队的工作职责 100% 契合！

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 16 学完了，把今天的问题和答案归档到 `01_daily/day16_wsd_annealing_olmo2.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
