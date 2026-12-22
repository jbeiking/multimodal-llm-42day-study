---
title: "Day 26：GRPO / PPO / DPO 对比深挖与零方差边界手算"
type: daily_task
day: 26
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

# 📅 Day 26：GRPO / PPO / DPO 对比深挖与零方差边界手算

**导航**：👈 上一天 [[day25_qwenvl_to_qwen25vl|Day 25]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day27_grounding_dino_ferret|Day 27]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 本日集中精力重点精读 **DeepSeekMath (GRPO)** (`#48`)（`#44/#45` 已分流至 Day 23，`#46` 至 Day 24，`#49` 至 Day 25，`#50` 至 Day 28），留足时间手算零方差边界与编写损失函数。
- [ ] 手算同组奖励全相同（零方差）与不同奖两种情况下的 GRPO 优势值，独立手写 35 行 `dpo_loss` 与 `grpo_loss`（含无偏非负 KL 项），讲清 GRPO 砍掉独立 Critic 网络后整体显存仍受采样副本与参考模型约束的客观事实。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / `verl` 预热：梳理 **`verl`（HybridFlow + Ray）** 与 `ms-swift` 的核心架构分工，阅读 `verl` GRPO 配置文件关键项（`data.train_files` Parquet 格式、`actor_rollout_ref.rollout.n` 组采样数、`kl_loss_coef`、`tensor_model_parallel_size` 与 Ray 资源池协同）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [48] 🔥 重点精读｜*DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models (GRPO)*
- **出处与编号**：`Zhihong Shao et al., DeepSeek-AI 2024 | arXiv:2402.03300`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：必须能默写 Section 4.1.1 公式 (3)(4)(5)！思考题：如果同一道题采样的 $G=8$ 个回答全都答对了（$r_1=\dots=r_8=1$），GRPO 的梯度是多少？工程上如何处理？

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 26 学完了，把今天的问题和答案归档到 `01_daily/day26_qwen3vl_deep_read.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
