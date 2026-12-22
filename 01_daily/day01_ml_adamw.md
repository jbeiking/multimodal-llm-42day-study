---
title: "Day 01：时间线核对与三大项目事实盘点（先查缺口再补课）"
type: daily_task
day: 1
week: 1
phase: "第一周：恢复项目事实与工程热身"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj3_msswift_qwen3vl_4stage]]"
tags:
  - week1
  - daily_task
  - cr01_fused
---

# 📅 Day 01：时间线核对与三大项目事实盘点（先查缺口再补课）

**导航**：[[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day02_svm_xgboost|Day 02]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 核对历史工作经历完整时间线；明确 项目前期阶段各阶段使用的模型基座，标清 `Qwen3-VL-4B`（2025-10-15 公开）的实际引入月份。
- [ ] 在 `proj1/proj2/proj3` 卡片中逐条区分「本人确认 / 团队结果 / 待核实 / 个人复现」，不把未确认阈值写成工作事实。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】从像素向量到预测：标出线性层输入/权重/偏置/输出维度，说明连续两层线性变换为何能合成一层，并用 10 分钟讲清 **ReLU / GELU / SiLU 激活函数**如何打破线性坍缩。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] Python / 工程热身：手写 JSONL / Parquet 流式解析校验（SQL 与链表题改为选做，时间让给 CR02 原理微练习）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [38] 🔥 重点精读｜*MiniCPM: Unveiling the Potential of Small Language Models with Scalable Training Strategies*
- **出处与编号**：`Shengding Hu et al. (OpenBMB), 2024 | arXiv:2404.06395`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点精读 WSD 学习率调度分析与退火期混入高质量 SFT/知识数据的实验曲线——直接为你简历中的“退火训练”提供最强学术理论支撑！

### [39] 📖 限时速读｜*2 OLMo 2 Furious (OLMo 2 Technical Report - Micro-Annealing Data Verification)*
- **出处与编号**：`AllenAI, 2024 | arXiv:2501.00656`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点精读 Dolmino 退火数据混合与 Micro-Annealing 代理消融实验：如何低成本测出一批新合成数据到底有没有正面贡献、重复采样几次最优。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 01 学完了，把今天的问题和答案归档到 `01_daily/day01_ml_adamw.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
