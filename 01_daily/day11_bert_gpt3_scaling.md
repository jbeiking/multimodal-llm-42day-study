---
title: "Day 11：视觉编码器基石：ViT 动态分块与 CLIP / SigLIP 2 图文对齐"
type: daily_task
day: 11
week: 2
phase: "第二周：核心原理、手撕基线与首批试投"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj1_relics_9_to_32]]"
tags:
  - week2
  - daily_task
  - cr01_fused
---

# 📅 Day 11：视觉编码器基石：ViT 动态分块与 CLIP / SigLIP 2 图文对齐

**导航**：👈 上一天 [[day10_transformer_mha|Day 10]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day12_rope_yarn_swiglu|Day 12]]  
**关联简历项目**：[[proj1_relics_9_to_32|🏺 项目1：世界知识·文物专项（9% → 32%）]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **ViT** (`#19`) 与 **CLIP** (`#51`)，速读 **SigLIP / SigLIP 2** (`#52`)；推导任意图像尺寸经 Patchify 与 2×2 Merge 后的视觉 Token 数。
- [ ] 用 20 行 PyTorch 独立手写 `CLIP 对称 InfoNCE Loss` 与 `SigLIP 成对 Sigmoid Loss`（理解负偏置 $b \approx -\ln(B-1)$ 如何对齐正负样本先验、减轻早期过度修正，实验常取 $-10$）。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】从 CNN 到 ViT：224×224 按 16×16 无重叠切块得 196 个图像块，讲清位置如何保留及区分图像块数与 `[CLS]` 特殊 token。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] Python / 算法热身：用 Python/Pandas 统计文物类别长尾分布占比 + 1 道 BFS/DFS 岛屿题（SQL 集中至 Day 16）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [19] 🔥 重点精读｜*An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale (ViT)*
- **出处与编号**：`Dosovitskiy et al., ICLR 2021 | arXiv:2010.11929`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点看 Figure 1、Section 3.1 与位置编码插值（当微调分辨率变大导致 Patch 网格变多时，预训练 1D/2D 位置编码如何做双线性插值？对比后来 Qwen2-VL 的原生 2D-RoPE！）。

### [51] 🔥 重点精读｜*Learning Transferable Visual Models From Natural Language Supervision (CLIP)*
- **出处与编号**：`Alec Radford et al., OpenAI, ICML 2021 | arXiv:2103.00020`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点看 Figure 3 伪代码（必须能逐行默写！）与 Section 2.2 构建 WIT 数据集的 Query-based 均衡收集策略。

### [52] 📖 限时速读｜*Sigmoid Loss for Language Image Pre-Training (SigLIP & SigLIP 2)*
- **出处与编号**：`Xiaohua Zhai et al., ICCV 2023 (arXiv:2303.15343) & SigLIP 2 (arXiv:2502.14786)`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：思考题：① SigLIP 中为什么必须引入一个可学习的负偏置项 $b$（初始设为 `-10`）？（正例比例仅 $1/B$，设负偏置接近先验 $-\ln(B-1)$ 可使初始预测贴近真实比例，减轻训练初期的大幅过度修正，论文表 4 实测取 $-10$ 较稳）② SigLIP 2 额外融合了哪几类监督信号来强化细粒度定位与密集特征？

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 11 学完了，把今天的问题和答案归档到 `01_daily/day11_bert_gpt3_scaling.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
