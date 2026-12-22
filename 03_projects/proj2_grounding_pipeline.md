---
title: "项目2：多模态Grounding数据全链路生产Pipeline构建与范式优化"
type: project
project_num: 2
status: 已唤醒核心细节
tags:
  - project
  - vlm_project
  - grounding
---

# 📐 项目2：多模态 Grounding 数据全链路生产 Pipeline 构建与范式优化

**导航**：[[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md) ｜ 重点排期：[[day02_svm_xgboost|Day 02]] · [[day03_kmeans_fasttext|Day 03]] · [[day18_rlhf_instructgpt_ppo|Day 18]] · [[day20_grpo_deepseek_r1_dapo|Day 20]] · [[day29_fineweb_datacomp|Day 29]] · [[day37_pytorch_coding_part1|Day 37]]

> [!quote] 简历定稿原文对照（已按真实经历校准）
> - **开源大模型部署适配**：完成 Qwen 系列等开源大模型在内部算力环境的部署、接口封装与批量推理适配，为多模态视觉定位数据规模化生产与先导验证提供稳定底座。
> - **全类型 Grounding 产线搭建**：打通图像筛选、坐标对齐与批量合成端到端生产 Pipeline，规模化生产**单目标 BBox、多目标 BBox、Pointing（点定位）及 Counting（计数）**四类定位数据。
> - **先导验证与训练格式提点**：在预训练与退火阶段开展格式消融验证，发现**将 BBox 嵌入自然语言 Caption（Grounded Caption）的训练范式较传统纯 BBox 格式稳定提升 2~3 个百分点**，并据此优化上游数据生产格式。

## ✅ 已唤醒核心王牌亮点（25k+ 面试杀手锏）
1. **覆盖四类核心定位数据**：单目标 BBox、多目标 BBox、**Pointing（点定位 `[x, y]`，具身 VLA 大脑最缺！）**、**Counting（目标计数）**。
2. **核心一手消融结论（`+2~3%`）**：在 Pretrain 与 Annealing 阶段，**将 BBox 嵌入自然语言 Caption（Grounded Caption）** 相比传统纯 BBox 格式稳定高出 **2~3 个百分点**。
   - **三层原理**：① 贴合预训练/退火阶段的密集自然语言建模分布，避免纯框列表造成的格式割裂与语言退化；② 坐标借由上下文属性词与空间相对关系获得丰富语义锚点；③ 强迫生成实体词时注意力精准对齐视觉 Patch，双向抑制幻觉。

## 🧠 待继续补充的工程细节槽位
- [ ] **开源模型部署型号与并发推理框架**（vLLM / 自研推理引擎 等）：`【待回忆填入】`
- [ ] **Pointing 落点规范与 Counting 组织格式**（如 Point-then-Count）及坐标归一化协议：`【待回忆填入】`
- [ ] **Grounded Caption 对比消融的评测集与数据量**：`【待回忆填入】`

### 推理与运行环境补充 [Codex | 2026-12-22]

- **本人本人确认**：推理以 vLLM 为主，少量使用 自研推理引擎。算力以国产 NPU/GPU 集群为主，用过 多款 NPU/GPU 加速卡。任务均通过内部平台提交，运行环境为 Linux。数据处理以 Python 为主，见 [[proj1_relics_9_to_32|数据处理方式]]。
- **仍待回忆**：Grounding 任务具体使用的模型、硬件与推理框架组合，自己负责的启动或调用步骤，以及如何控制并发和统计吞吐。暂不将某款卡指定给某项任务。

## 🔗 关联每日任务（自动聚合）
```base
filters:
  and:
    - 'file.inFolder("01_daily")'
    - 'file.hasLink("proj2_grounding_pipeline")'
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
