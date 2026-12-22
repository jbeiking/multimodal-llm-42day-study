---
title: "Day 12：跨模态连接器与视觉指令微调：LLaVA 与 LoRA 原理"
type: daily_task
day: 12
week: 2
phase: "第二周：核心原理、手撕基线与首批试投"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj3_msswift_qwen3vl_4stage]]"
tags:
  - week2
  - daily_task
  - cr01_fused
---

# 📅 Day 12：跨模态连接器与视觉指令微调：LLaVA 与 LoRA 原理

**导航**：👈 上一天 [[day11_bert_gpt3_scaling|Day 11]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day13_gqa_flashattn_vllm|Day 13]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **LLaVA** (`#55`) 与 **LoRA** (`#41`)，速读 **LIMA** (`#42`)；画出 ViT + Projector + LLM 数据流，列出冻结不同模块时梯度更新的参数范围。
- [ ] 手写工业级 `LoRALinear`（含 `A` 高斯/`B` 全零初始化、`scaling = alpha / r` 与 `merge()` 推理零延迟合并）。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】区分原始 Transformer Encoder-Decoder、Decoder-only LLM、视觉编码器与连接器；画一张图文问答完整数据流，标清冻结不同模块时的可训练参数（完整 LoRA 手写顺延至 Day 24 结合实操完成）。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] 算法热身：1 道回溯（全排列/组合总和）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [55] 🔥 重点精读｜*Visual Instruction Tuning (LLaVA)*
- **出处与编号**：`Haotian Liu et al., NeurIPS 2023 | arXiv:2304.08485`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点精读 Section 3（GPT-4 辅助合成三类多模态数据：多轮对话、详细描述、复杂推理）与两阶段训练（Stage 1 仅训 Projector 对齐特征 → Stage 2 放开 LLM 指令微调）。

### [41] 🔥 重点精读｜*LoRA: Low-Rank Adaptation of Large Language Models (附 QLoRA)*
- **出处与编号**：`Edward Hu et al., ICLR 2022 (arXiv:2106.09685) / Dettmers et al., NeurIPS 2023 (arXiv:2305.14314)`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：思考题：① 为什么不能把 $A$ 和 $B$ 都初始化为 0？（鞍点梯度全为 0 无法更新！）② 引入 $\alpha / r$ 缩放系数的工程目的是什么？（调大或调小秩 $r$ 时无需重新大范围网格搜索学习率！）

### [42] 📖 限时速读｜*LIMA: Less Is More for Alignment*
- **出处与编号**：`Chunting Zhou et al., NeurIPS 2023 | arXiv:2305.11206`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：深刻理解预训练/退火阶段（学知识与能力底座）与 SFT 阶段（学交互格式与输出风格规范）的职责分工。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 12 学完了，把今天的问题和答案归档到 `01_daily/day12_rope_yarn_swiglu.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
