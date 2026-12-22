---
title: "Day 28：【第 4 周半日复盘】训练排障清单固化与第 2 批岗位投递"
type: daily_task
day: 28
week: 4
phase: "第四周：防OOM拆分训练验证与ms-swift 4.x实操"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj3_msswift_qwen3vl_4stage]]"
tags:
  - week4
  - daily_task
  - cr01_fused
---

# 📅 Day 28：【第 4 周半日复盘】训练排障清单固化与第 2 批岗位投递

**导航**：👈 上一天 [[day27_grounding_dino_ferret|Day 27]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day29_fineweb_datacomp|Day 29]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 汇总本周训练实验记录、实测 OOM 边界及 **`ms-swift`（前三阶段）→ `verl + Ray`（GRPO）** 衔接答辩要点（明确区分“百图跑通流程”与“历史全量结果”，以及个人调参/数据配置职责边界）。
- [ ] 推进第 2 批 8~10 个社招岗投递（保持 12 直接多模态数据 : 5 具身/智驾 : 3 冲刺的配比），记录约面与面试反馈（半日休整）。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] 归档本周全部问答与实测参数。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [50] 📖 限时速读｜*DAPO: An Open-Source LLM Reinforcement Learning System at Scale*
- **出处与编号**：`Qiying Yu et al., ByteDance Seed 2025 | arXiv:2503.14476`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：掌握原生 GRPO 的长度偏置（Sample-level 长度归一化导致长错误样本每个 token 惩罚偏轻，引发错误废话变长）以及 Clip-Higher (`eps_high=0.28, eps_low=0.2`) 保持探索熵的实战技巧。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 28 学完了，把今天的问题和答案归档到 `01_daily/day28_week4_vlm_review.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
