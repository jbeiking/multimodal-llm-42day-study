---
title: "Day 17：精确/近似去重（pHash + Embedding）与按实体防泄漏切分"
type: daily_task
day: 17
week: 3
phase: "第三周：打造可重跑的多模态数据工程流水线"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj1_relics_9_to_32]]"
tags:
  - week3
  - daily_task
  - cr01_fused
---

# 📅 Day 17：精确/近似去重（pHash + Embedding）与按实体防泄漏切分

**导航**：👈 上一天 [[day16_wsd_annealing_olmo2|Day 16]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day18_rlhf_instructgpt_ppo|Day 18]]  
**关联简历项目**：[[proj1_relics_9_to_32|🏺 项目1：世界知识·文物专项（9% → 32%）]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **DataComp** (`#67`)，理解质量阈值过滤（CLIP Score）+ 视觉聚类分布对齐双管齐下的核心收益。
- [ ] 对比内容哈希（MD5/SHA256）、图像 `pHash` 与特征余弦相似度近邻去重，人工抽检误删（False Positive）与漏删（False Negative）；实现**先按实体/物体聚类分组、再切分 Train/Val/Test** 防止同一文物多角度跨集泄漏！

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：1 道合并区间 / 拓扑排序题。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [67] 🔥 重点精读｜*DataComp: In Search of the Next Generation of Multimodal Datasets*
- **出处与编号**：`Samir Yitzhak Gadre et al., NeurIPS 2023 | arXiv:2304.14108`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点看 `Basic Filtering + CLIP Score Top 30% ∩ Image-based Clustering`（赢家基线方案）：证明**质量过滤（CLIP 分数）与分布对齐多样性筛选（视觉特征聚类）双管齐下**最强！

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 17 学完了，把今天的问题和答案归档到 `01_daily/day17_sft_lima_lora.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
