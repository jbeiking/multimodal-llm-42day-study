---
title: "Day 13：Qwen-VL 四代架构对比与图像预处理/坐标对齐实测"
type: daily_task
day: 13
week: 2
phase: "第二周：核心原理、手撕基线与首批试投"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj2_grounding_pipeline]]"
tags:
  - week2
  - daily_task
  - cr01_fused
---

# 📅 Day 13：Qwen-VL 四代架构对比与图像预处理/坐标对齐实测

**导航**：👈 上一天 [[day12_rope_yarn_swiglu|Day 12]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day14_week2_mini_qwen|Day 14]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 重点精读 **`Qwen3-VL Technical Report`** (`#62`) 与 [[qwen3_vl_report]]，速读 **Qwen3** (`#37`)，吃透 **Interleaved-MRoPE、DeepStack 多层特征融合、Text-Based Time Alignment**。
- [ ] 对照 Qwen2.5-VL / Qwen3-VL 预处理配置实测一张测试图，核对缩放尺寸、坐标映射往返精度与最终视觉 Token 长度。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】以“左侧有铭文的青铜器在哪里”为例，端到端讲清图像表示如何进入 `Qwen3-VL` 参与预测、哪些步骤影响小目标定位、为什么坐标还原必须核对预处理。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] 算法热身：1 道二叉树最近公共祖先（LCA，按时间选做）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [62] 🔥 重点精读｜*Qwen3-VL Technical Report*（配套精读卡：[[qwen3_vl_report|Qwen3-VL 技术报告精读]]）
- **出处与编号**：`Qwen Team, Alibaba, Nov 2025 | arXiv:2511.21631`
- **阅读要求**：带着 1 个工程问题精读相关章节，产出代码/图示/对照表
- **思考锚点**：面试必背三大夺分点：① 旧版 M-RoPE 把频率分块（比如低频全归宽度、高频全归时间）有什么弊端？Interleaved-MRoPE 改成 `(t, h, w, t, h, w...)` 频段交错分布解决了什么问题？② DeepStack 从 ViT 多个中间层抽特征通过轻量级 Merger 注入 LLM 前几层残差流，为什么能显著改善细节感知与图文对齐速度？③ Qwen3-VL 中 Grounding 坐标重新采用 `[0, 1000]` 归一化坐标相对 2.5-VL 绝对像素坐标有何考量？

### [37] 📖 限时速读｜*Qwen3 Technical Report*
- **出处与编号**：`Qwen Team, Alibaba, 2025 | arXiv:2505.09388`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：理解 Qwen3 Dense（含 4B 规格，正是 Qwen3-VL-4B 的语言基座来源！）架构超参、Thinking Budget 控制与四阶段后训练流水线。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 13 学完了，把今天的问题和答案归档到 `01_daily/day13_gqa_flashattn_vllm.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
