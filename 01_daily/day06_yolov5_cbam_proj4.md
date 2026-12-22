---
title: "Day 06：四阶段训练链路核对与本科 YOLOv5 检测项目口径校准"
type: daily_task
day: 6
week: 1
phase: "第一周：恢复项目事实与工程热身"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj4_yolov5_small_obj]]"
tags:
  - week1
  - daily_task
  - cr01_fused
---

# 📅 Day 06：四阶段训练链路核对与本科 YOLOv5 检测项目口径校准

**导航**：👈 上一天 [[day05_faster_rcnn_fpn_nms|Day 05]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day07_week1_review|Day 07]]  
**关联简历项目**：[[proj4_yolov5_small_obj|🎯 项目4：本科改进 YOLOv5 小目标检测]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 画出 `Pretrain → Annealing → SFT → GRPO` 四阶段输入格式、输出目标与检查点继承关系，标出本人实际负责的步骤，未知超参留空待实操补全。
- [ ] 打开 [[proj4_yolov5_small_obj]] 核对本科项目的 AP 口径（AP50 / AP50:95 / 小目标 AP）与测速条件（同分辨率/硬件/批量），无法核实则采用保守说法，不凭空编造剪枝细节。

### 🧠 CR02 基础原理直觉与手算微练习（60m）
- [ ] 【CR02 基础原理 60m】画 YOLO 主干、FPN/PANet 融合与检测头，区分 FPN、通道注意力与空间注意力各解决什么问题；先画出 CBAM 每步张量形状（完整手写选做）。

### 💻 每日基础硬通货（Python / 算法手撕 + 复盘）
- [ ] Python 工程手撕：画出 CBAM 张量形状流转 + 1 道栈/队列基础题（CBAM 完整代码可按进度选做）。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

### [14] 📖 限时速读｜*Feature Pyramid Networks for Object Detection (FPN)*
- **出处与编号**：`Tsung-Yi Lin et al., CVPR 2017 | arXiv:1612.03144`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点看 Figure 1 四种金字塔结构对比与 Section 3 Top-down pathway and lateral connections（为何横向连接前要先用 $1\times 1$ 卷积对齐通道数？）。

### [18] 📖 限时速读｜*CBAM: Convolutional Block Attention Module*
- **出处与编号**：`Sanghyun Woo et al., ECCV 2018 | arXiv:1807.06521`
- **阅读要求**：限时 20~30 分钟速读，只记做法、局限与 1 道面试追问
- **思考锚点**：重点看 Figure 2、Figure 3 与消融实验（为什么先过 Channel 再串联 Spatial 效果优于并联或颠倒顺序？）。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 06 学完了，把今天的问题和答案归档到 `01_daily/day06_yolov5_cbam_proj4.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
