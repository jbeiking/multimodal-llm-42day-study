---
title: "Day 27：离线多模态奖励单测与 A800 短序列原生 GRPO 实测"
type: daily_task
day: 27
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

# 📅 Day 27：离线多模态奖励单测与 A800 短序列原生 GRPO 实测

**导航**：👈 上一天 [[day26_qwen3vl_deep_read|Day 26]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day28_week4_vlm_review|Day 28]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 先离线编写并单测多模态奖励打分逻辑（覆盖空框、畸形 JSON、重复框、答错但格式正确等正反例），并对照 **真实工作框架 `verl`（基于 Ray 的 GRPO 配置与 Parquet 输入）** 与 **个人单卡复现框架 `ms-swift`** 各自的参数映射（面试时严格区分“原项目团队用 `verl` 跑 GRPO、我负责调数据配置和学习率”与“个人云卡复现”）。
- [ ] 在 A800 80G 卡上从可用 SFT 策略起步，先测原生生成短答案 GRPO：`--use_vllm false --num_generations 2 --generation_batch_size 2 --max_completion_length 128`（确保总生成数是 `G` 与 `world_size × per_device_bs` 公倍数，不同时设 `steps_per_generation`），检查截断率、组内全同奖比例与梯度有限性；稳定后再试 `G=4`；仅在需提速且留足 15% 显存余量时再单独试 `--use_vllm true --vllm_mode colocate --sleep_level 1 --offload_model true --offload_optimizer true --vllm_gpu_memory_utilization 0.30`。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] 释放云卡并整理训练显存账本与排错日志。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

> 今日无新增论文阅读任务，专注完成上述项目唤醒、工程流水线、云端实操或全真模拟面试闭环（如需查背景文献可按需翻阅 [[00_paper_catalog|72篇三级论文目录]]）。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 27 学完了，把今天的问题和答案归档到 `01_daily/day27_grounding_dino_ferret.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
