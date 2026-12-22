---
title: "Day 05：文物 Benchmark（9% → 32%）分母、评分规则与防泄漏核查"
type: daily_task
day: 5
week: 1
phase: "第一周：恢复项目事实与工程热身"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj1_relics_9_to_32]]"
tags:
  - week1
  - daily_task
  - cr01_fused
---

# 📅 Day 05：文物 Benchmark（9% → 32%）分母、评分规则与防泄漏核查

**导航**：👈 上一天 [[day04_resnet_rmsnorm|Day 04]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day06_yolov5_cbam_proj4|Day 06]]  
**关联简历项目**：[[proj1_relics_9_to_32|🏺 项目1：世界知识·文物专项（9% → 32%）]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 在 [[proj1_relics_9_to_32]] 中梳理清楚 9% 与 32% 的评测集题量/分母、题型评分规则，明确表述为 **+23 个百分点**；列出同一文物多角度照片跨集泄漏风险及两项尚未排除的干扰因素（如基座或算力变化）。
- [ ] 限时速读 `MMBench / MMMU` 与 `POPE` 评测错误归因框架（感知错误 vs 知识缺失 vs 推理错误）。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】下采样如何影响微小目标：对比 640×640 在步幅 4（160×160）与步幅 16（40×40）的特征图尺度，解释 8 像素宽目标为何难定位及高分辨率头的算力代价。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] Python 工程手撕：实现 64-bit `pHash` 图像感知哈希去重（二分题选做）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [70] 📖 限时速读｜*MMBench: Is Your Multi-Modal Model an All-around Player? & MMMU (Massive Multi-discipline Multimodal Understanding)*
- **出处与编号**：`Liu et al., ECCV 2024 (arXiv:2307.06281) / Yue et al., CVPR 2024 (arXiv:2311.16502)`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点看 MMMU 的 Error Analysis 分类框架（感知错误 Perceptual Error vs 缺乏领域知识 Lack of Knowledge vs 推理链错误 Reasoning Error）——拿来复盘你文物评测集从 9% 到 32% 分别消灭了哪类错误，专业度拉满！

### [71] 📖 限时速读｜*Evaluating Object Hallucination in Large Vision-Language Models (POPE) & VLMEvalKit Docs*
- **出处与编号**：`Yifan Li et al., EMNLP 2023 | arXiv:2305.10355 & OpenCompass VLMEvalKit`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：掌握 Random / Popular / Adversarial 三档负样本构造方式对抑制并评测多模态幻觉（如不存在的器物纹饰或不存在的 Grounding 目标）的启发。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 05 学完了，把今天的问题和答案归档到 `01_daily/day05_faster_rcnn_fpn_nms.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
