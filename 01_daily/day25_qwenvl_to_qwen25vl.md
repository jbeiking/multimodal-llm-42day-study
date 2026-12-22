---
title: "Day 25：短序列 4B LoRA SFT 实测（峰值显存、吞吐与适配器重载）"
type: daily_task
day: 25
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

# 📅 Day 25：短序列 4B LoRA SFT 实测（峰值显存、吞吐与适配器重载）

**导航**：👈 上一天 [[day24_anyres_internvl25|Day 24]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day26_qwen3vl_deep_read|Day 26]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 按 CR01 起测参数启动短序列单图 LoRA SFT：`BF16`、`--max_pixels 200704`、`--max_length 1024`、`--gradient_checkpointing true`、`--per_device_train_batch_size 1 --gradient_accumulation_steps 4`；先用最长样本跑 3~5 次完整更新，打印视觉 Token 数、未截断标签数与整卡峰值显存。
- [ ] 验证保存后的 LoRA 适配器重新加载推理，抽查输出并与昨日基线对比（记录单步耗时与费用；小目标模糊时单独调高 `--max_pixels` 复测）。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：1 道优先队列/堆高频题。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [49] 📖 限时速读｜*DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning*
- **出处与编号**：`DeepSeek-AI, 2025 | arXiv:2501.12948`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：理解为什么在大规模推理 RL 中不用神经过程奖励模型（PRM）而坚持用确定性的 Accuracy Reward + Format Reward（防止模型钻神经网络打分器的漏洞发生 Reward Hacking）。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 25 学完了，把今天的问题和答案归档到 `01_daily/day25_qwenvl_to_qwen25vl.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
