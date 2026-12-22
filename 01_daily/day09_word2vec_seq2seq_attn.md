---
title: "Day 09：Transformer 核心精读与 Causal Multi-Head Attention 盲写"
type: daily_task
day: 9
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

# 📅 Day 09：Transformer 核心精读与 Causal Multi-Head Attention 盲写

**导航**：👈 上一天 [[day08_vit_swin_detr|Day 08]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day10_transformer_mha|Day 10]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **Transformer** (`#25`) 核心章节（Scaled Dot-Product、$\sqrt{d_k}$ 方差推导、Multi-Head 维度切分），速读 **DETR** (`#21`) 理解集合预测桥梁。
- [ ] 不调 `nn.MultiheadAttention`，独立盲写带 `causal_mask` 与 `key_padding_mask` 的 MHA，并写单测验证：修改未来位置 token 绝对不改变较早位置输出！

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】单头自注意力彻底吃透：手算 练习 B（缩放分数 $[0,\ln 3]$、值 $[2,10] \to$ 权重 $[1/4,3/4]$ 输出 $8$；加因果掩码后输出 $2$），讲清 $Q/K/V$ 来源、缩放与掩码作用（多头完整盲写安排在明日 Day 10 硬门槛通关）。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] 算法热身：15 分钟默写快速选择 QuickSelect（第 K 大元素）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [25] 🔥 重点精读｜*Attention Is All You Need (Transformer)*
- **出处与编号**：`Vaswani et al., NeurIPS 2017 | arXiv:1706.03762`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：面试必问三连：① 严格推导假设 $q_i, k_j \sim \mathcal{N}(0, 1)$ 独立时 $\text{Var}(q \cdot k) = d_k$，不除以 $\sqrt{d_k}$ 会引发什么后果？② Multi-Head 总参数量相比单头增加了吗？（没有，依然是 $4d_{\text{model}}^2$！）③ Encoder-Decoder Cross-Attention 的 $Q$ 和 $K, V$ 分别来自哪里？

### [21] 📖 限时速读｜*End-to-End Object Detection with Transformers (DETR)*
- **出处与编号**：`Nicolas Carion et al., ECCV 2020 | arXiv:2005.12872`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：理解集合预测损失（Bipartite Matching Hungarian Loss）为什么不需要 NMS 后处理，以及为什么原版 DETR 收敛慢、小目标弱。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 09 学完了，把今天的问题和答案归档到 `01_daily/day09_word2vec_seq2seq_attn.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
