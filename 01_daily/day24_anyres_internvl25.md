---
title: "Day 24：`Qwen3-VL-4B` LoRA SFT 环境核查与基线输出冻结"
type: daily_task
day: 24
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

# 📅 Day 24：`Qwen3-VL-4B` LoRA SFT 环境核查与基线输出冻结

**导航**：👈 上一天 [[day23_flamingo_blip2_llava|Day 23]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day25_qwenvl_to_qwen25vl|Day 25]]  
**关联简历项目**：[[proj3_msswift_qwen3vl_4stage|🧪 项目3：ms-swift 与 Qwen3-VL-4B 四阶段验证]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 租用云卡（24G 4090 或优先 A800 80G），拉取 `Qwen3-VL-4B-Instruct`，打印实际可训练参数量与冻结模块状态（确认 `--tuner_type lora --lora_rank 8 --freeze_vit true --freeze_aligner true`），核验全参/LoRA 下 ViT 与连接器冻结开关是否生效。
- [ ] 先保存原始未微调基座在验证集上的基线输出与格式解析率，作为后续对比锚点。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：1 道图/课程表拓扑排序题。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [46] 📖 限时速读｜*Direct Preference Optimization: Your Language Model is Secretly a Reward Model (DPO)*
- **出处与编号**：`Rafailov et al., NeurIPS 2023 | arXiv:2305.18290`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：熟记公式 $\mathcal{L}_{\text{DPO}} = -\mathbb{E}[\log \sigma(\beta \log \frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)} - \beta \log \frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)})]$ 及其梯度权重物理意义。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 24 学完了，把今天的问题和答案归档到 `01_daily/day24_anyres_internvl25.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
