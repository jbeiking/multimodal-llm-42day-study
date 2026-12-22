---
title: "Day 30：同图同框构造三组对比格式与 Token/截断统计"
type: daily_task
day: 30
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

# 📅 Day 30：同图同框构造三组对比格式与 Token/截断统计

**导航**：👈 上一天 [[day29_fineweb_datacomp|Day 29]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day31_mmmu_pope_decontam|Day 31]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 基于完全相同的原图与标注框，批量生成三组受控数据：① **纯 BBox 组**；② **描述与框分列组**；③ **BBox 嵌入 Caption 组**。
- [ ] 用真实 Tokenizer 统计三组样本的 Token 长度分布、最大长度截断比例与图像覆盖率，验证三组坐标映射 100% 等价。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：1 道树/图遍历题。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

> 今日无新增论文阅读任务，专注完成上述项目唤醒、工程流水线、云端实操或全真模拟面试闭环（如需查背景文献可按需翻阅 [[00_paper_catalog|72篇三级论文目录]]）。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 30 学完了，把今天的问题和答案归档到 `01_daily/day30_sharegpt4v_datajuicer.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
