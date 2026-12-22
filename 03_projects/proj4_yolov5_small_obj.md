---
title: "项目4：本科课题——基于改进YOLOv5的小目标检测与分类算法研究"
type: project
project_num: 4
status: 待唤醒补全
tags:
  - project
  - yolov5
  - cbam
---

# 🎯 项目4：基于改进 YOLOv5 的小目标检测与分类算法研究

**导航**：[[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md) ｜ 重点排期：[[day06_yolov5_cbam_proj4|Day 06]] · [[day07_week1_review|Day 07]]

> [!quote] 简历定稿原文对照
> - 针对密集及微小目标检测中深层特征易丢失的问题，基于 PyTorch 与 OpenCV 改进 YOLOv5 架构，引入**微目标检测头**并融合 **CBAM 注意力模块**与 **Transformer Encoder**；在 VisDrone 数据集上使小目标检测 **AP 提升 15 个百分点**，同时通过结构优化使**推理速度提升 20%**。

## 🧠 休眠工程细节唤醒槽位
- [ ] **新增 P2 微目标检测头位置**（4 倍下采样 `160×160` 参与 FPN+PANet 融合）：`【确认细节】`
- [ ] **面试必问自洽点**：加了 P2 头、CBAM 与 Transformer Encoder，为何推理速度反而提升 20%？（如裁掉冗余 P5 大目标头 / 通道精简 / FP16 导出）：`【待回忆确认】`

## 🔗 关联每日任务（自动聚合）
```base
filters:
  and:
    - 'file.inFolder("01_daily")'
    - 'file.hasLink("proj4_yolov5_small_obj")'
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
