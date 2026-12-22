---
title: "Day 08：概率损失、AdamW 优化器与三大归一化（BN/LN/RMSNorm）"
type: daily_task
day: 8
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

# 📅 Day 08：概率损失、AdamW 优化器与三大归一化（BN/LN/RMSNorm）

**导航**：👈 上一天 [[day07_week1_review|Day 07]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day09_word2vec_seq2seq_attn|Day 09]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 手推交叉熵与 KL 散度等价关系；速读 `Adam / AdamW / ResNet / RMSNorm`，讲清为何大模型弃用 BN、采用 Pre-RMSNorm 与解耦权重衰减。
- [ ] 手写带 `ignore_index=-100`（Prompt 掩码）的交叉熵损失与 `MyRMSNorm`，与 PyTorch 官方实现逐元素对齐误差 `< 1e-5`。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】文本如何变成向量与下一词概率：走通 `token ID → Embedding → 上下文表示 → logits → Softmax → Next-Token CE Loss`，区分输入表示与输出概率。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] Python / 算法热身：1 道动态规划基础题（SQL 统一集中至 Day 16 过 3 模板）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [01] 📖 限时速读｜*Adam: A Method for Stochastic Optimization*
- **出处与编号**：`Kingma & Ba, ICLR 2015 | arXiv:1412.6980`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点阅读 Section 2 Algorithm 1 与 Section 3 初始化偏差修正推导。思考题：① 为什么训练初期 $m_t, v_t$ 需要除以 $(1-\beta_1^t)$ 和 $(1-\beta_2^t)$？② 大模型训练中 $\beta_2$ 为什么常从默认的 0.999 调为 0.95？

### [02] 📖 限时速读｜*Decoupled Weight Decay Regularization (AdamW)*
- **出处与编号**：`Loshchilov & Hutter, ICLR 2019 | arXiv:1711.05101`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点对比 Algorithm 2 中 L2 regularization（粉底公式）与 Decoupled weight decay（绿底公式）。思考题：为什么在 Adam 中把 $\lambda w$ 加进梯度会被 $\sqrt{v_t}$ 缩放从而削弱大梯度参数的正则效果？

### [10] 📖 限时速读｜*Deep Residual Learning for Image Recognition (ResNet)*
- **出处与编号**：`Kaiming He et al., CVPR 2016 | arXiv:1512.03385`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：精读 Section 3.1~3.2 与 Bottleneck $1\times 1 \to 3\times 3 \to 1\times 1$ 结构。思考题：反向传播时 $\frac{\partial \mathcal{L}}{\partial x_l} = \frac{\partial \mathcal{L}}{\partial x_L}(1 + \frac{\partial}{\partial x_l}\sum \mathcal{F})$ 中的常数 `1` 起了什么决定性作用？

### [12] 📖 限时速读｜*Layer Normalization & Root Mean Square Layer Normalization (RMSNorm)*
- **出处与编号**：`Ba et al. (arXiv:1607.06450) / Zhang & Sennrich (NeurIPS 2019 | arXiv:1910.07467)`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：面试必答题：① 为什么 NLP 和多模态大模型不用 BN？② RMSNorm 去掉了中心化（减均值 $\mu$）为什么效果不降反升且节省 7%~40% 归一化耗时？

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 08 学完了，把今天的问题和答案归档到 `01_daily/day08_vit_swin_detr.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
