---
title: "Day 03：Grounding 消融口径梳理（纯框 vs 分列 vs BBox 嵌入 Caption）"
type: daily_task
day: 3
week: 1
phase: "第一周：恢复项目事实与工程热身"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj2_grounding_pipeline]]"
tags:
  - week1
  - daily_task
  - cr01_fused
---

# 📅 Day 03：Grounding 消融口径梳理（纯框 vs 分列 vs BBox 嵌入 Caption）

**导航**：👈 上一天 [[day02_svm_xgboost|Day 02]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day04_resnet_rmsnorm|Day 04]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 在同一张图片和同一组标注框上，构造「纯 BBox」「描述与框分列」「BBox 嵌入 Caption」三种训练样本格式。
- [ ] 列出公平比较时必须固定的变量（初始权重、评测指标、等样本 vs 等 Token 预算），明确如何区分“额外描述信息”与“内嵌格式”的贡献；补齐 [[proj2_grounding_pipeline]]。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】CNN 怎样识别边缘：手算 3×3 竖边核 `[-1,0,1]` 互相关（见 练习 A，响应 $3/0/-3$），讲清局部连接、共享权重与多输出通道。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] Python 工程手撕：手写 `NMS` 非极大值抑制（SQL 统一集中至 Day 16，滑窗题选做）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [61] 🔥 重点精读｜*Qwen2.5-VL Technical Report*
- **出处与编号**：`Qwen Team, Alibaba 2025 | arXiv:2502.13923`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：重点看 ViT Window Attention（$112\times 112$ 窗口大小，仅第 7/15/23/31 层全局注意力）如何让高分辨率大图视觉编码速度质变，以及结构化 JSON `{"bbox_2d": [x1, y1, x2, y2], "label": "..."}` Grounding 规范。

### [60] 📖 限时速读｜*Qwen2-VL: Enhancing Vision-Language Model's Perception of the World at Any Resolution*
- **出处与编号**：`Peng Wang et al., Alibaba 2024 | arXiv:2409.12191`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点看 Figure 2 M-RoPE 如何让纯文本退化为等价的 1D-RoPE（文本 token 的 $t=h=w$ 位置 ID 完全相同！），而图像 token 固定 $t$、分别递增行列 $(h, w)$！

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 03 学完了，把今天的问题和答案归档到 `01_daily/day03_kmeans_fasttext.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
