---
title: "Day 23：小模型随机初始化演示 `PT → Annealing` 退火与学习率曲线"
type: daily_task
day: 23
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

# 📅 Day 23：小模型随机初始化演示 `PT → Annealing` 退火与学习率曲线

**导航**：👈 上一天 [[day22_clip_siglip2|Day 22]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day24_anyres_internvl25|Day 24]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 不硬撑单卡 4B 全参！用轻量化小模型（0.5B 级或迷你 Config）演示 `from_config` 随机初始化、保存、重载恢复，以及固定小数据下恒定学习率（Stable）与线性衰减退火（Decay）的学习率曲线对比（注：不把降学习率后 Loss 陡降误当成唯一通过标准）。
- [ ] 用许可的 100~200 张公开图按实体划分留出集，跑通端到端推理合成与坐标复原检查，结束后及时释放显存。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：手写 Cosine / WSD（Warmup-Stable-Decay）学习率调度器。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [44] 📖 限时速读｜*Proximal Policy Optimization Algorithms (PPO)*
- **出处与编号**：`John Schulman et al., OpenAI 2017 | arXiv:1707.06347`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：必须看懂 $\min(\rho_t A_t, \text{clip}(\rho_t, 1-\epsilon, 1+\epsilon)A_t)$ 在优势 $A_t > 0$（好动作，限制概率涨太猛防崩盘）和 $A_t < 0$（坏动作，限制概率跌太猛）两种情况下的截断边界！

### [45] 📖 限时速读｜*Training language models to follow instructions with human feedback (InstructGPT)*
- **出处与编号**：`Long Ouyang et al., NeurIPS 2022 | arXiv:2203.02155`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：理解什么是对齐税（Alignment Tax）以及 InstructGPT 为什么要在 RL 损失里混入预训练语言建模损失（PPO-ptx）防止通用知识退化。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 23 学完了，把今天的问题和答案归档到 `01_daily/day23_flamingo_blip2_llava.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
