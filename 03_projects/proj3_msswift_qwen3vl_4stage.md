---
title: "项目3：基于ms-swift与Qwen3-VL-4B的全阶段训练数据有效性验证"
type: project
project_num: 3
status: 待唤醒补全
tags:
  - project
  - vlm_project
  - ms_swift
  - verl
  - grpo
---

# 🧪 项目3：基于 `ms-swift` 与 `Qwen3-VL-4B` 的全阶段训练数据有效性验证

> [!important] [Codex | 2026-12-22] 本人已确认本项目的框架分工
> **ms-swift（预训练 → 退火 → SFT）→ verl（GRPO，使用过 Ray）**。以下保留的旧简历引文和 `swift rlhf` 示例不能用来说明当时的 GRPO 实现。

**导航**：[[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md) ｜ 关联论文：[[qwen3_vl_report|Qwen3-VL 技术报告]] ｜ 重点排期：[[day01_ml_adamw|Day 01]] · [[day13_gqa_flashattn_vllm|Day 13]] · [[day22_clip_siglip2|Day 22]] · [[day25_qwenvl_to_qwen25vl|Day 25]] · [[day26_qwen3vl_deep_read|Day 26]] · [[day27_grounding_dino_ferret|Day 27]] · [[day38_pytorch_coding_part2|Day 38]]

> [!quote] 简历定稿原文对照
> - **零先验实验基座构建**：为排除开源模型固有预训练权重的先验记忆干扰，基于 **Qwen3-VL-4B** 架构打掉（重置）模型权重，搭建纯净、可复现的数据有效性消融验证基座。
> - **四阶段训练链路打通**：依托 **ms-swift** 训练框架，使用内部自产多模态数据依次开展 **预训练（Pretrain）→ 退火训练（Annealing）→ 监督微调（SFT）→ GRPO 强化学习** 全流程训练验证实验。
> - **数据收益量化与反哺**：跟踪各训练阶段的 Loss 收敛态势与下游评测指标增益，定量评估各批次图文数据质量及数据配比有效性，直接反哺上游数据生产与清洗策略调优。

## 🧠 休眠工程细节唤醒槽位
- [ ] **打掉权重的精确模块范围**（全模型 `from_config` 随机初始化 vs 保留 ViT 重置 Merger+LLM）及总 Token 预算：`【待回忆填入】`
- [ ] **四阶段超参与数据配比**（`swift pt` / 退火线性衰减 / `swift sft` / `swift rlhf --rlhf_type grpo` 奖励函数与显存调度）：`【待回忆填入】`
- [ ] **一次反哺上游数据修正的真实案例**：`【待回忆填入】`

### 训练职责与框架归属 [Codex | 2026-12-22]

- **本人本人确认**：在内部平台提交 Linux 训练任务。个人在训练环节的操作限于调整数据配置和学习率等训练参数。使用 verl 进行 GRPO 训练时用过 Ray。
- **表述范围**：面试时可讲自己调整了哪些配置、为什么调、如何观察结果。框架源码开发、奖励函数实现、Ray 集群搭建及权重重置实现均未确认为个人职责。
- **已核实**：本人确认同一条四阶段验证链中，前三阶段使用 ms-swift，最后的 GRPO 使用 verl。SFT 检查点如何交给 verl、当时具体调整过的参数值仍待回忆。
- **面试表述**：我参与了多模态训练数据的四阶段验证。团队用 ms-swift 完成预训练、退火和监督微调，再用 verl 做 GRPO。我主要负责调整数据配置和学习率等训练参数，通过内部平台提交 Linux 训练任务。

## 🔗 关联每日任务（自动聚合）
```base
filters:
  and:
    - 'file.inFolder("01_daily")'
    - 'file.hasLink("proj3_msswift_qwen3vl_4stage")'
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
