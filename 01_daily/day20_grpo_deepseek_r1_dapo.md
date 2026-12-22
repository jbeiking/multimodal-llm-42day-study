---
title: "Day 20：Grounding 几何/语义质检自动化与分层抽检报表"
type: daily_task
day: 20
week: 3
phase: "第三周：打造可重跑的多模态数据工程流水线"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj2_grounding_pipeline]]"
tags:
  - week3
  - daily_task
  - cr01_fused
---

# 📅 Day 20：Grounding 几何/语义质检自动化与分层抽检报表

**导航**：👈 上一天 [[day19_dpo_simpo|Day 19]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day21_week3_review|Day 21]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 编写自动化定位质检测试集：覆盖越界框、退化框（$x_1 \ge x_2$ 或面积过小）、高重叠重复框、空心物体点坐标有效性及计数与标注框数量不符检测。
- [ ] 用 OpenCV/PIL 自动批量渲染可视化抽检图网格，输出按任务类型与错误原因分层的 SQL 质检报表。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：限时盲写 `GIoU + NMS` 并通过边界用例测试。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

> 今日无新增论文阅读任务，专注完成上述项目唤醒、工程流水线、云端实操或全真模拟面试闭环（如需查背景文献可按需翻阅 [[00_paper_catalog|72篇三级论文目录]]）。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 20 学完了，把今天的问题和答案归档到 `01_daily/day20_grpo_deepseek_r1_dapo.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
