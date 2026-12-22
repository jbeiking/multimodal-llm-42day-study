---
title: "AI与多模态大模型42天伴学与AI伴学协同总控主页"
type: moc
date: 2026-12-22
tags:
  - moc
  - dual_agent
  - cr01_fused
---

# 🎯 AI 与多模态大模型 42 天伴学与AI 伴学协同总控主页（CR01 融合定稿版）

**快捷导航**：[学习进度总览](STATUS.md)    ｜ [[00_paper_catalog|📚 72篇三级论文目录]]   

> [!important] 双模型交叉验证定稿要点（CR01）
> 1. **论文降压分层**：72 条目录保留作地图，执行严格按 **16 重点精读 + 24 限时速读 + 32 按需备查**，省出 ~106h 投入项目唤醒、SQL/并发数据流水线与真题实操。
> 2. **稳健试投节奏**：第 1 周先核对项目事实与时间线（暂不裸投），第 2 周补完核心原理与基础手撕后，于 **Day 14 启动首批 5 岗试投**（投递配比：**12 直接多模态数据/合成/评测 + 5 具身/智驾 + 3 后训练冲刺**）。
> 3. **防 OOM 云端实操 & 真实框架对齐**：`Qwen3-VL-4B`（约 44.38 亿参数）拆分为小模型 PT/退火 + 4B LoRA SFT + 短序列原生 GRPO，并同步对接真实工作的 **`ms-swift`（PT/退火/SFT）+ `verl`（GRPO/Ray）** 分工；前两周融入 CR02 模型原理微练习（Day 10 保留完整 MHA 硬门槛），全周期 SQL 收敛至 Day 16 三模板。

---

## 🏆 简历四大核心项目唤醒总入口

| 项目 | 简历项目记忆唤醒与面试攻防卡 | 重点攻坚排期 |
| :---: | :--- | :--- |
| **项目 1** | [[proj1_relics_9_to_32\|🏺 世界知识·文物专项多模态数据构建（9% → 32%，+23 个百分点）]] | Day 04, 05, 15, 16, 17, 36 |
| **项目 2** | [[proj2_grounding_pipeline\|📐 Grounding 全类型生产（BBox/Pointing/Counting）+ BBox-in-Caption 提点 2~3%]] | Day 02, 03, 18~21, 29~35, 37 |
| **项目 3** | [[proj3_msswift_qwen3vl_4stage\|🧪 ms-swift + 重置权重 Qwen3-VL-4B 四阶段（PT→退火→SFT→GRPO）]] | Day 01, 08~14, 22~28, 38 |
| **项目 4** | [[proj4_yolov5_small_obj\|🎯 本科课题：改进 YOLOv5 + 微目标检测头 + CBAM]] | Day 06 |

---

## 🗓️ 6 周 42 天融合定稿逐日导航表

### 第一周（Day 01 – Day 07）：恢复项目事实、核对时间线与 Python/SQL/算法热身

| Day | 当日任务主页（点击直达） | 当日定向论文 | 关联项目 |
| :---: | :--- | :--- | :---: |
| `Day 01` | [[day01_ml_adamw\|Day 01：时间线核对与三大项目事实盘点（先查缺口再补课）]] | `#38`(🔥)、`#39`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 02` | [[day02_svm_xgboost\|Day 02：Grounding 全链路故事线还原（单/多目标 BBox、Pointing、Counting）]] | `#63`(🔥)、`#65`(📖) | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 03` | [[day03_kmeans_fasttext\|Day 03：Grounding 消融口径梳理（纯框 vs 分列 vs BBox 嵌入 Caption）]] | `#61`(🔥)、`#60`(📖) | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 04` | [[day04_resnet_rmsnorm\|Day 04：文物专项数据流复盘（分类、图像复杂度与防幻觉合成）]] | `#68`(🔥) | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 05` | [[day05_faster_rcnn_fpn_nms\|Day 05：文物 Benchmark（9% → 32%）分母、评分规则与防泄漏核查]] | `#70`(📖)、`#71`(📖) | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 06` | [[day06_yolov5_cbam_proj4\|Day 06：四阶段训练链路核对与本科 YOLOv5 检测项目口径校准]] | `#14`(📖)、`#18`(📖) | [[proj4_yolov5_small_obj\|🎯 项目4]] |
| `Day 07` | [[day07_week1_review\|Day 07：【第 1 周半日复盘】30 分钟项目录音自测与缺口清单定稿]] | *复盘 / 工程实操 / 模拟面* | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |

### 第二周（Day 08 – Day 14）：核心模型原理、PyTorch 手撕基线 + Day 14 首批 5 岗试投

| Day | 当日任务主页（点击直达） | 当日定向论文 | 关联项目 |
| :---: | :--- | :--- | :---: |
| `Day 08` | [[day08_vit_swin_detr\|Day 08：概率损失、AdamW 优化器与三大归一化（BN/LN/RMSNorm）]] | `#01`(📖)、`#02`(📖)、`#10`(📖)、`#12`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 09` | [[day09_word2vec_seq2seq_attn\|Day 09：Transformer 核心精读与 Causal Multi-Head Attention 盲写]] | `#25`(🔥)、`#21`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 10` | [[day10_transformer_mha\|Day 10：RoPE、GQA、FlashAttention-2、vLLM PagedAttention 与显存账本]] | `#34`(🔥)、`#29`(📖)、`#32`(📖)、`#33`(📖) | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 11` | [[day11_bert_gpt3_scaling\|Day 11：视觉编码器基石：ViT 动态分块与 CLIP / SigLIP 2 图文对齐]] | `#19`(🔥)、`#51`(🔥)、`#52`(📖) | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 12` | [[day12_rope_yarn_swiglu\|Day 12：跨模态连接器与视觉指令微调：LLaVA 与 LoRA 原理]] | `#55`(🔥)、`#41`(🔥)、`#42`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 13` | [[day13_gqa_flashattn_vllm\|Day 13：Qwen-VL 四代架构对比与图像预处理/坐标对齐实测]] | `#62`(🔥)、`#37`(📖) | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 14` | [[day14_week2_mini_qwen\|Day 14：【第 2 周复盘 + 首批 5 岗试投启动日】白板推演 Qwen3-VL 并开启市场校准]] | *复盘 / 工程实操 / 模拟面* | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |

### 第三周（Day 15 – Day 21）：交付可断点续跑的多模态数据工程流水线 + 千万图吞吐验收

| Day | 当日任务主页（点击直达） | 当日定向论文 | 关联项目 |
| :---: | :--- | :--- | :---: |
| `Day 15` | [[day15_llama3_qwen3_reports\|Day 15：数据清单 Schema、流式 JSONL 读取与坏行隔离]] | `#66`(🔥)、`#08`(📖) | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 16` | [[day16_wsd_annealing_olmo2\|Day 16：SQL 窗口函数去重、分层统计与 Data-Juicer 算子体系]] | `#69`(🔥) | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 17` | [[day17_sft_lima_lora\|Day 17：精确/近似去重（pHash + Embedding）与按实体防泄漏切分]] | `#67`(🔥) | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 18` | [[day18_rlhf_instructgpt_ppo\|Day 18：异步并发推理客户端：限流、超时、指数退避重试与吞吐压测]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 19` | [[day19_dpo_simpo\|Day 19：分片调度、断点续跑与幂等写入（工程核心验收）]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 20` | [[day20_grpo_deepseek_r1_dapo\|Day 20：Grounding 几何/语义质检自动化与分层抽检报表]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 21` | [[day21_week3_review\|Day 21：【第 3 周验收日】千万图 8 卡吞吐成本估算与端到端流水线演示]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |

### 第四周（Day 22 – Day 28）：防 OOM 拆分云端 `ms-swift 4.x` 实验（小模型 PT/退火 + 4B LoRA + 短 GRPO）

| Day | 当日任务主页（点击直达） | 当日定向论文 | 关联项目 |
| :---: | :--- | :--- | :---: |
| `Day 22` | [[day22_clip_siglip2\|Day 22：`ms-swift 4.x` 官方协议精读与 PT/SFT/GRPO 数据样本检查]] | `#72`(🔥) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 23` | [[day23_flamingo_blip2_llava\|Day 23：小模型随机初始化演示 `PT → Annealing` 退火与学习率曲线]] | `#44`(📖)、`#45`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 24` | [[day24_anyres_internvl25\|Day 24：`Qwen3-VL-4B` LoRA SFT 环境核查与基线输出冻结]] | `#46`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 25` | [[day25_qwenvl_to_qwen25vl\|Day 25：短序列 4B LoRA SFT 实测（峰值显存、吞吐与适配器重载）]] | `#49`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 26` | [[day26_qwen3vl_deep_read\|Day 26：GRPO / PPO / DPO 对比深挖与零方差边界手算]] | `#48`(🔥) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 27` | [[day27_grounding_dino_ferret\|Day 27：离线多模态奖励单测与 A800 短序列原生 GRPO 实测]] | *复盘 / 工程实操 / 模拟面* | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 28` | [[day28_week4_vlm_review\|Day 28：【第 4 周半日复盘】训练排障清单固化与第 2 批岗位投递]] | `#50`(📖) | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |

### 第五周（Day 29 – Day 35）：公开许可数据三组 Grounding 格式对照实验与 3 分钟作品演示

| Day | 当日任务主页（点击直达） | 当日定向论文 | 关联项目 |
| :---: | :--- | :--- | :---: |
| `Day 29` | [[day29_fineweb_datacomp\|Day 29：实验设计规范：公开数据许可、实体划分与先写评测标准]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 30` | [[day30_sharegpt4v_datajuicer\|Day 30：同图同框构造三组对比格式与 Token/截断统计]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 31` | [[day31_mmmu_pope_decontam\|Day 31：基线评测跑通与多目标一对一匹配指标实现]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 32` | [[day32_msswift_docs_protocol\|Day 32：三组对照微调执行（或无卡预算下的数据与评测完整交付）]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 33` | [[day33_gpu_lab1_vlm_pipeline\|Day 33：验证集细粒度错误分桶分析（遮挡 / 尺寸 / 数量）]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 34` | [[day34_gpu_lab2_3_pt_anneal_sft\|Day 34：留出测试集终评与不确定性报告（区分个人实验与原工作）]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 35` | [[day35_week5_review\|Day 35：【第 5 周验收日】干净环境复跑最小样例与 3 分钟演示沉淀]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |

### 第六周（Day 36 – Day 42）：按面试反馈补缺、全真压力模拟面与 `目标总包` 谈薪冲刺

| Day | 当日任务主页（点击直达） | 当日定向论文 | 关联项目 |
| :---: | :--- | :--- | :---: |
| `Day 36` | [[day36_gpu_lab4_grpo_rl\|Day 36：【模拟面 1】文物专项深度五连问（分布/难例/泄漏/评分/个人贡献）]] | *复盘 / 工程实操 / 模拟面* | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 37` | [[day37_pytorch_coding_part1\|Day 37：【模拟面 2】Grounding 定位专场 + 限时手写坐标还原与 IoU]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 38` | [[day38_pytorch_coding_part2\|Day 38：【模拟面 3】训练排障专场（OOM 定位与单变量复测法）]] | *复盘 / 工程实操 / 模拟面* | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 39` | [[day39_mock_interview_relics\|Day 39：【模拟面 4】大规模多模态数据系统设计（吞吐/失败恢复/分层抽检）]] | *复盘 / 工程实操 / 模拟面* | [[proj2_grounding_pipeline\|📐 项目2]] |
| `Day 40` | [[day40_mock_interview_grounding_grpo\|Day 40：【实战综合刷题日】按真实面试错题限时写 Python / SQL / PyTorch 各一题]] | *复盘 / 工程实操 / 模拟面* | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
| `Day 41` | [[day41_system_design_rehearsal\|Day 41：【模拟面 5】主管面与 HR 谈薪彩排（区分固定薪与浮动奖金）]] | *复盘 / 工程实操 / 模拟面* | [[proj1_relics_9_to_32\|🏺 项目1]] |
| `Day 42` | [[day42_final_launch\|Day 42：【终极收官复盘】投递漏斗复盘与下一阶段冲刺决策]] | *复盘 / 工程实操 / 模拟面* | [[proj3_msswift_qwen3vl_4stage\|🧪 项目3]] |
