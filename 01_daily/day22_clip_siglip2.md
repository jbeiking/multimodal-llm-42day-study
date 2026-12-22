---
title: "Day 22：`ms-swift 4.x` 官方协议精读与 PT/SFT/GRPO 数据样本检查"
type: daily_task
day: 22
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

# 📅 Day 22：`ms-swift 4.x` 官方协议精读与 PT/SFT/GRPO 数据样本检查

**导航**：👈 上一天 [[day21_week3_review|Day 21]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day23_flamingo_blip2_llava|Day 23]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **`ms-swift 4.x` 官方文档** (`#72`，对应前三阶段 PT/退火/SFT，注意新版用 `--tuner_type`）并浏览 **`verl` 官方快速开始与 GRPO 配置文档**（对应真实工作中的 GRPO 阶段 + Ray 调度，明确 SFT Checkpoint 如何导出给 `verl` 接力及 Parquet 数据列格式）。
- [ ] 构造 PT（无对话模板）、SFT（含 `images` 与 `messages`）、GRPO（含 `solution` 真值）三类迷你 JSONL，打印套用模板后的真实 token 序列与 `labels != -100` 监督位置，严查答案泄漏与图片路径错误。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：1 道数组/子数组和题。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [72] 🔥 重点精读｜*SWIFT: A Scalable lightWeight Infrastructure for Fine-Tuning (ms-swift 官方技术文档与论文)*
- **出处与编号**：`Yuze Zhao et al., ModelScope Team | arXiv:2408.05517 & swift.readthedocs.io (Qwen3-VL & GRPO Docs)`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：必须把 `swift pt`、`swift sft`、`swift rlhf --rlhf_type grpo` 的核心 CLI 参数、三模块冻结开关（`--freeze_vit` 等）以及 GRPO Colocate vLLM 睡眠卸载显存机制背得如同呼吸一样自然！

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 22 学完了，把今天的问题和答案归档到 `01_daily/day22_clip_siglip2.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
