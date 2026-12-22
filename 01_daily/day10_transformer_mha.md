---
title: "Day 10：RoPE、GQA、FlashAttention-2、vLLM PagedAttention 与显存账本"
type: daily_task
day: 10
week: 2
phase: "第二周：核心原理、手撕基线与首批试投"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj2_grounding_pipeline]]"
tags:
  - week2
  - daily_task
  - cr01_fused
---

# 📅 Day 10：RoPE、GQA、FlashAttention-2、vLLM PagedAttention 与显存账本

**导航**：👈 上一天 [[day09_word2vec_seq2seq_attn|Day 09]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day11_bert_gpt3_scaling|Day 11]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **vLLM / PagedAttention** (`#34`)，速读 **RoPE / GQA / FlashAttention-2** (`#29/#32/#33`)，吃透 Prefill vs Decode 瓶颈与连续批处理吞吐优化。
- [ ] 手写一维 `RoPE` + 带 `KV Cache` 的 `GQA`；给定 `Qwen3-VL-4B`（约 44.38 亿参数）手算训练态（49.6~74.4 GiB 情景口径）与推理 KV Cache 字节数。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 + 融合硬门槛 60m】从单头跨到多头：画出完整现代解码器块（RoPE、因果掩码、残差、Pre-RMSNorm、FFN），**硬性完成不调 `nn.MultiheadAttention` 的完整 Causal Multi-Head Self-Attention 盲写**（关掉 dropout 验证改未来 token 不影响早期输出）；带缓存 GQA 可选做或延后至第 4 周。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] 算法热身：手写 `LRU Cache`（哈希+双向链表，高频必考）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [34] 🔥 重点精读｜*Efficient Memory Management for Large Language Model Serving with PagedAttention (vLLM)*
- **出处与编号**：`Woosuk Kwon et al., SOSP 2023 | arXiv:2309.06180`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：理解 KV Block Table 逻辑块到物理块映射、Continuous Batching（连续批处理）以及 Prefix Caching（共享系统提示词前缀缓存）对批量数据合成吞吐的巨大提升。

### [29] 📖 限时速读｜*RoFormer: Enhanced Transformer with Rotary Position Embedding (RoPE)*
- **出处与编号**：`Jianlin Su et al., 2021 | arXiv:2104.09864`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：掌握二维分块稀疏旋转矩阵如何化简为向量逐元素乘法加 `[-x2, x1]` 拼接的 $O(d)$ 高效实现，以及远程衰减性质。

### [32] 📖 限时速读｜*GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints*
- **出处与编号**：`Ainslie et al., EMNLP 2023 | arXiv:2305.13245`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：搞清 `num_attention_heads` 与 `num_key_value_heads` 的分组广播张量形状变换。

### [33] 📖 限时速读｜*FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning*
- **出处与编号**：`Tri Dao, ICLR 2024 | arXiv:2307.08691 (附 FlashAttention-1 NeurIPS 2022)`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：面试必问：Online Softmax 如何在不知道全局最大值的条件下分块一遍扫描算出精确的 Softmax（没有任何近似，是 Exact Attention！）？

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 10 学完了，把今天的问题和答案归档到 `01_daily/day10_transformer_mha.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
