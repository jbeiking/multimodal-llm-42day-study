---
title: "项目1：世界知识·文物专项多模态数据构建与先导验证（9%→32%）"
type: project
project_num: 1
status: 待唤醒补全
tags:
  - project
  - vlm_project
---

# 🏺 项目1：世界知识多模态项目 —— 文物专项数据构建与先导验证（`9% → 32%`）

**导航**：[[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md) ｜ 重点排期：[[day04_resnet_rmsnorm|Day 04]] · [[day05_faster_rcnn_fpn_nms|Day 05]] · [[day15_llama3_qwen3_reports|Day 15]] · [[day16_wsd_annealing_olmo2|Day 16]] · [[day17_sft_lima_lora|Day 17]] · [[day36_gpu_lab4_grpo_rl|Day 36]]

> [!quote] 简历定稿原文对照
> - **分类与图像复杂度打标**：针对通用多模态模型在长尾文物知识领域识别率低的问题，梳理文物多级分类体系并设计图像视觉复杂度打标方案，对原始图文样本进行分层筛选与去噪，提升知识密度与样本分布均衡性。
> - **细粒度 Caption 与 QA 生产**：结合开源大模型与领域规则批量合成高精度文物描述（Caption）及多维度视觉问答（QA）数据，覆盖器物形制、年代纹饰特征与历史文化知识。
> - **先导验证与评测提点**：建立“小规模先导训练 → Benchmark 评测 → Badcase 归因”闭环，持续迭代提示词与过滤阈值，驱动模型在对应文物专项 Benchmark 上的准确率从 **9% 大幅提升至 32%（+23个百分点）**。

## 🧠 休眠工程细节唤醒槽位
- [ ] **评测集构成与初始 `9%` 根因**：题量、题型与三大典型 Badcase：`【待回忆填入】`
- [ ] **分类树与图像复杂度打标定义**：分类大类、高低复杂度分层规则与配比策略：`【待回忆填入】`
- [ ] **防幻觉合成与测试集去污染（Decontamination）**：元数据 Prompt 锚定 + pHash/CLIP 近邻去重：`【待回忆填入】`

### 工作期间的数据处理方式 [Codex | 2026-12-22]

- **本人本人确认**：日常数据处理主要用 Python，工作中接触过 JSON、JSONL 和 Parquet 三种格式。此前这份多模态工作没有 SQL 使用需求。
- **平台与个人操作**：内部训练平台提供 Spark，个人在使用 verl 做 GRPO 训练时用过 Ray。尚未确认本人编写 Spark 作业或使用 Ray 做图文清洗。
- **项目归属待核实**：以上是整段工作经历的共通背景。文物专项中哪种格式存原始数据、哪种用于交付，以及每步的输入输出仍待回忆。

## 🔗 关联每日任务（自动聚合）
```base
filters:
  and:
    - 'file.inFolder("01_daily")'
    - 'file.hasLink("proj1_relics_9_to_32")'
properties:
  note.day:
    displayName: "Day"
  note.title:
    displayName: "当日主题"
  note.status:
    displayName: "状态"
  note.qa_count:
    displayName: "问答数"
views:
  - type: table
    name: "关联每日任务"
    sort:
      - property: day
        direction: ASC
    order:
      - day
      - title
      - status
      - qa_count
```
