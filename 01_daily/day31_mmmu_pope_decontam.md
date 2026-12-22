---
title: "Day 31：基线评测跑通与多目标一对一匹配指标实现"
type: daily_task
day: 31
week: 5
phase: "第五周：可复现公开数据对照实验（作品集级）"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj2_grounding_pipeline]]"
tags:
  - week5
  - daily_task
  - cr01_fused
---

# 📅 Day 31：基线评测跑通与多目标一对一匹配指标实现

**导航**：👈 上一天 [[day30_sharegpt4v_datajuicer|Day 30]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day32_msswift_docs_protocol|Day 32]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 在验证集上跑通未微调基座基线评测：单目标报告 IoU@0.5 / IoU@0.7 达标率，多目标实现基于匈牙利匹配或贪心 IoU 匹配的一对一 Precision / Recall / F1 及误检/漏检统计。
- [ ] 确认评测脚本可一键复跑、输出结构化 JSON 与明细 CSV。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / Parquet 热身：用 Python (`pyarrow` / `pandas` / `duckdb`) 统计多模态 Parquet 分桶指标，1 道二分/排序题。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

> 今日无新增论文阅读任务，专注完成上述项目唤醒、工程流水线、云端实操或全真模拟面试闭环（如需查背景文献可按需翻阅 [[00_paper_catalog|72篇三级论文目录]]）。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 31 学完了，把今天的问题和答案归档到 `01_daily/day31_mmmu_pope_decontam.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
