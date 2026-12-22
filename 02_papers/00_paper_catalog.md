---
title: "72篇AI与多模态大模型核心论文及技术文档三级分层目录"
type: paper_index
date: 2026-12-22
tags:
  - paper_catalog
  - cr01_fused
---

# 📚 72 篇 AI 与多模态大模型核心论文及技术文档三级分层目录

**导航**：[[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  

> [!info] 三级执行分级（已按 CR01 双模型交叉验证定稿，修正原 52/20 分类计数）
> - **🔥 重点精读（共 16 条）**：编号 `19, 25, 34, 38, 41, 48, 51, 55, 61, 62, 63, 66, 67, 68, 69, 72` —— 只读与项目/面试强相关的核心章节或代码，每条产出一段代码、图示或对照表。
> - **📖 限时速读（共 24 条）**：编号 `01, 02, 08, 10, 12, 14, 18, 21, 29, 32, 33, 37, 39, 42, 44, 45, 46, 49, 50, 52, 60, 65, 70, 71` —— 每条限时 20~30 分钟，只记核心做法、局限与 1 个高频追问。
> - **🗂️ 按需备查（共 32 条）**：其余编号作为知识地图保留不删，面试遇到或好奇时随时查阅，绝不挤占写代码、数据流水线与试投时间。
> - 重点单篇精读示例：[[qwen3_vl_report|Qwen3-VL 技术报告精读]]。

## 📌 机器学习与优化基石（共 8 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `01` | 📖 限时速读 | **Adam: A Method for Stochastic Optimization** | `Kingma & Ba, ICLR 2015，arXiv:1412.6980` | [[day08_vit_swin_detr\|Day 08]] |
| `02` | 📖 限时速读 | **Decoupled Weight Decay Regularization (AdamW)** | `Loshchilov & Hutter, ICLR 2019，arXiv:1711.05101` | [[day08_vit_swin_detr\|Day 08]] |
| `03` | 🗂️ 按需备查 | **Dropout: A Simple Way to Prevent Neural Networks from Overfitting** | `Srivastava et al., JMLR 2014` | *按需备查* |
| `04` | 🗂️ 按需备查 | **Support-Vector Networks & Random Forests** | `Cortes & Vapnik (1995) / Leo Breiman (Machine Learning, 2001)` | *按需备查* |
| `05` | 🗂️ 按需备查 | **XGBoost: A Scalable Tree Boosting System** | `Tianqi Chen & Carlos Guestrin, KDD 2016，arXiv:1603.02754` | *按需备查* |
| `06` | 🗂️ 按需备查 | **LightGBM: A Highly Efficient Gradient Boosting Decision Tree** | `Ke et al., NeurIPS 2017` | *按需备查* |
| `07` | 🗂️ 按需备查 | **Visualizing Data using t-SNE (附 UMAP 对比)** | `van der Maaten & Hinton, JMLR 2008 (UMAP: arXiv:1802.03426)` | *按需备查* |
| `08` | 📖 限时速读 | **Bag of Tricks for Efficient Text Classification (fastText)** | `Joulin et al., EACL 2017，arXiv:1607.01759` | [[day15_llama3_qwen3_reports\|Day 15]] |

## 📌 深度学习与计算机视觉（共 13 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `09` | 🗂️ 按需备查 | **AlexNet (NeurIPS 2012) & VGG: Very Deep Convolutional Networks** | `Krizhevsky et al. (2012) / Simonyan & Zisserman (ICLR 2015，arXiv:1409.1556)` | *按需备查* |
| `10` | 📖 限时速读 | **Deep Residual Learning for Image Recognition (ResNet)** | `Kaiming He et al., CVPR 2016，arXiv:1512.03385` | [[day08_vit_swin_detr\|Day 08]] |
| `11` | 🗂️ 按需备查 | **Batch Normalization: Accelerating Deep Network Training** | `Ioffe & Szegedy, ICML 2015，arXiv:1502.03167` | *按需备查* |
| `12` | 📖 限时速读 | **Layer Normalization & Root Mean Square Layer Normalization (RMSNorm)** | `Ba et al. (arXiv:1607.06450) / Zhang & Sennrich (NeurIPS 2019，arXiv:1910.07467)` | [[day08_vit_swin_detr\|Day 08]] |
| `13` | 🗂️ 按需备查 | **Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks** | `Shaoqing Ren et al., NeurIPS 2015，arXiv:1506.01497` | *按需备查* |
| `14` | 📖 限时速读 | **Feature Pyramid Networks for Object Detection (FPN)** | `Tsung-Yi Lin et al., CVPR 2017，arXiv:1612.03144` | [[day06_yolov5_cbam_proj4\|Day 06]] |
| `15` | 🗂️ 按需备查 | **Focal Loss for Dense Object Detection (RetinaNet)** | `Tsung-Yi Lin et al., ICCV 2017，arXiv:1708.02002` | *按需备查* |
| `16` | 🗂️ 按需备查 | **YOLOv3: An Incremental Improvement & PANet (Path Aggregation Network)** | `Redmon & Farhadi (arXiv:1804.02767) / Liu et al. (CVPR 2018，arXiv:1803.01534)` | *按需备查* |
| `17` | 🗂️ 按需备查 | **Squeeze-and-Excitation Networks (SENet)** | `Jie Hu et al., CVPR 2018，arXiv:1709.01507` | *按需备查* |
| `18` | 📖 限时速读 | **CBAM: Convolutional Block Attention Module** | `Sanghyun Woo et al., ECCV 2018，arXiv:1807.06521` | [[day06_yolov5_cbam_proj4\|Day 06]] |
| `19` | 🔥 重点精读 | **An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale (ViT)** | `Dosovitskiy et al., ICLR 2021，arXiv:2010.11929` | [[day11_bert_gpt3_scaling\|Day 11]] |
| `20` | 🗂️ 按需备查 | **Swin Transformer & Masked Autoencoders (MAE)** | `Liu et al. (ICCV 2021，arXiv:2103.14030) / Kaiming He et al. (CVPR 2022，arXiv:2111.06377)` | *按需备查* |
| `21` | 📖 限时速读 | **End-to-End Object Detection with Transformers (DETR)** | `Nicolas Carion et al., ECCV 2020，arXiv:2005.12872` | [[day09_word2vec_seq2seq_attn\|Day 09]] |

## 📌 NLP与Transformer奠基（共 6 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `22` | 🗂️ 按需备查 | **Distributed Representations of Words and Phrases and their Compositionality (Word2Vec)** | `Mikolov et al., NeurIPS 2013，arXiv:1310.4546` | *按需备查* |
| `23` | 🗂️ 按需备查 | **Sequence to Sequence Learning with Neural Networks** | `Sutskever, Vinyals & Le, NeurIPS 2014，arXiv:1409.3215` | *按需备查* |
| `24` | 🗂️ 按需备查 | **Neural Machine Translation by Jointly Learning to Align and Translate** | `Bahdanau, Cho & Bengio, ICLR 2015，arXiv:1409.0473` | *按需备查* |
| `25` | 🔥 重点精读 | **Attention Is All You Need (Transformer)** | `Vaswani et al., NeurIPS 2017，arXiv:1706.03762` | [[day09_word2vec_seq2seq_attn\|Day 09]] |
| `26` | 🗂️ 按需备查 | **BERT: Pre-training of Deep Bidirectional Transformers (附 T5 对比)** | `Devlin et al., NAACL 2019 (arXiv:1810.04805) / Raffel et al., JMLR 2020 (arXiv:1910.10683)` | *按需备查* |
| `27` | 🗂️ 按需备查 | **Language Models are Few-Shot Learners (GPT-3, 附 GPT-2)** | `Tom Brown et al., NeurIPS 2020，arXiv:2005.14165` | *按需备查* |

## 📌 现代LLM架构与系统（共 11 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `28` | 🗂️ 按需备查 | **Scaling Laws for Neural Language Models & Training Compute-Optimal LLMs (Chinchilla)** | `Kaplan et al. (arXiv:2001.08361) / Hoffmann et al. (arXiv:2203.15556)` | *按需备查* |
| `29` | 📖 限时速读 | **RoFormer: Enhanced Transformer with Rotary Position Embedding (RoPE)** | `Jianlin Su et al., 2021，arXiv:2104.09864` | [[day10_transformer_mha\|Day 10]] |
| `30` | 🗂️ 按需备查 | **YaRN: Efficient Context Window Extension of Large Language Models** | `Bowen Peng et al., ICLR 2024，arXiv:2309.00071` | *按需备查* |
| `31` | 🗂️ 按需备查 | **GLU Variants Improve Transformer (SwiGLU)** | `Noam Shazeer, 2020，arXiv:2002.05202` | *按需备查* |
| `32` | 📖 限时速读 | **GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints** | `Ainslie et al., EMNLP 2023，arXiv:2305.13245` | [[day10_transformer_mha\|Day 10]] |
| `33` | 📖 限时速读 | **FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning** | `Tri Dao, ICLR 2024，arXiv:2307.08691 (附 FlashAttention-1 NeurIPS 2022)` | [[day10_transformer_mha\|Day 10]] |
| `34` | 🔥 重点精读 | **Efficient Memory Management for Large Language Model Serving with PagedAttention (vLLM)** | `Woosuk Kwon et al., SOSP 2023，arXiv:2309.06180` | [[day10_transformer_mha\|Day 10]] |
| `35` | 🗂️ 按需备查 | **LLaMA: Open and Efficient Foundation Language Models & Llama 2** | `Touvron et al., 2023，arXiv:2302.13971 & arXiv:2307.09288` | *按需备查* |
| `36` | 🗂️ 按需备查 | **The Llama 3 Herd of Models** | `Meta AI, 2024，arXiv:2407.21783` | *按需备查* |
| `37` | 📖 限时速读 | **Qwen3 Technical Report** | `Qwen Team, Alibaba, 2025，arXiv:2505.09388` | [[day13_gqa_flashattn_vllm\|Day 13]] |
| `40` | 🗂️ 按需备查 | **DeepSeek-V2 & DeepSeek-V3 Technical Report** | `DeepSeek-AI, 2024，arXiv:2405.04434 & arXiv:2412.19437` | *按需备查* |

## 📌 预训练退火与后训练对齐（共 12 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `38` | 🔥 重点精读 | **MiniCPM: Unveiling the Potential of Small Language Models with Scalable Training Strategies** | `Shengding Hu et al. (OpenBMB), 2024，arXiv:2404.06395` | [[day01_ml_adamw\|Day 01]] |
| `39` | 📖 限时速读 | **2 OLMo 2 Furious (OLMo 2 Technical Report - Micro-Annealing Data Verification)** | `AllenAI, 2024，arXiv:2501.00656` | [[day01_ml_adamw\|Day 01]] |
| `41` | 🔥 重点精读 | **LoRA: Low-Rank Adaptation of Large Language Models (附 QLoRA)** | `Edward Hu et al., ICLR 2022 (arXiv:2106.09685) / Dettmers et al., NeurIPS 2023 (arXiv:2305.14314)` | [[day12_rope_yarn_swiglu\|Day 12]] |
| `42` | 📖 限时速读 | **LIMA: Less Is More for Alignment** | `Chunting Zhou et al., NeurIPS 2023，arXiv:2305.11206` | [[day12_rope_yarn_swiglu\|Day 12]] |
| `43` | 🗂️ 按需备查 | **Self-Instruct & WizardLM: Empowering LLMs to Follow Complex Instructions (Evol-Instruct)** | `Wang et al. (ACL 2023，arXiv:2212.10560) / Xu et al. (ICLR 2024，arXiv:2304.12244)` | *按需备查* |
| `44` | 📖 限时速读 | **Proximal Policy Optimization Algorithms (PPO)** | `John Schulman et al., OpenAI 2017，arXiv:1707.06347` | [[day23_flamingo_blip2_llava\|Day 23]] |
| `45` | 📖 限时速读 | **Training language models to follow instructions with human feedback (InstructGPT)** | `Long Ouyang et al., NeurIPS 2022，arXiv:2203.02155` | [[day23_flamingo_blip2_llava\|Day 23]] |
| `46` | 📖 限时速读 | **Direct Preference Optimization: Your Language Model is Secretly a Reward Model (DPO)** | `Rafailov et al., NeurIPS 2023，arXiv:2305.18290` | [[day24_anyres_internvl25\|Day 24]] |
| `47` | 🗂️ 按需备查 | **SimPO: Simple Preference Optimization with a Reference-Free Reward** | `Yu Meng et al., NeurIPS 2024，arXiv:2405.14734` | *按需备查* |
| `48` | 🔥 重点精读 | **DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models (GRPO)** | `Zhihong Shao et al., DeepSeek-AI 2024，arXiv:2402.03300` | [[day26_qwen3vl_deep_read\|Day 26]] |
| `49` | 📖 限时速读 | **DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning** | `DeepSeek-AI, 2025，arXiv:2501.12948` | [[day25_qwenvl_to_qwen25vl\|Day 25]] |
| `50` | 📖 限时速读 | **DAPO: An Open-Source LLM Reinforcement Learning System at Scale** | `Qiying Yu et al., ByteDance Seed 2025，arXiv:2503.14476` | [[day28_week4_vlm_review\|Day 28]] |

## 📌 多模态大模型VLM演进（共 12 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `51` | 🔥 重点精读 | **Learning Transferable Visual Models From Natural Language Supervision (CLIP)** | `Alec Radford et al., OpenAI, ICML 2021，arXiv:2103.00020` | [[day11_bert_gpt3_scaling\|Day 11]] |
| `52` | 📖 限时速读 | **Sigmoid Loss for Language Image Pre-Training (SigLIP & SigLIP 2)** | `Xiaohua Zhai et al., ICCV 2023 (arXiv:2303.15343) & SigLIP 2 (arXiv:2502.14786)` | [[day11_bert_gpt3_scaling\|Day 11]] |
| `53` | 🗂️ 按需备查 | **Flamingo: a Visual Language Model for Few-Shot Learning** | `Alayrac et al., DeepMind, NeurIPS 2022，arXiv:2204.14198` | *按需备查* |
| `54` | 🗂️ 按需备查 | **BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and LLMs** | `Junnan Li et al., ICML 2023，arXiv:2301.12597` | *按需备查* |
| `55` | 🔥 重点精读 | **Visual Instruction Tuning (LLaVA)** | `Haotian Liu et al., NeurIPS 2023，arXiv:2304.08485` | [[day12_rope_yarn_swiglu\|Day 12]] |
| `56` | 🗂️ 按需备查 | **Improved Baselines with Visual Instruction Tuning (LLaVA-1.5 & LLaVA-OneVision)** | `Haotian Liu et al., CVPR 2024 (arXiv:2310.03744) & OneVision (arXiv:2408.03326)` | *按需备查* |
| `57` | 🗂️ 按需备查 | **Expanding Performance Boundaries of Open-Source Multimodal Models (InternVL 2.5)** | `OpenGVLab / Shanghai AI Lab, 2024，arXiv:2412.05271` | *按需备查* |
| `58` | 🗂️ 按需备查 | **Cambrian-1: A Fully Open, Vision-Centric Exploration of Multimodal LLMs** | `Shengbang Tong et al. (NYU / Yann LeCun 组), NeurIPS 2024，arXiv:2406.16860` | *按需备查* |
| `59` | 🗂️ 按需备查 | **Qwen-VL: A Versatile Vision-Language Model for Understanding, Localization, Text Reading** | `Jinze Bai et al., Alibaba 2023，arXiv:2308.12966` | *按需备查* |
| `60` | 📖 限时速读 | **Qwen2-VL: Enhancing Vision-Language Model's Perception of the World at Any Resolution** | `Peng Wang et al., Alibaba 2024，arXiv:2409.12191` | [[day03_kmeans_fasttext\|Day 03]] |
| `61` | 🔥 重点精读 | **Qwen2.5-VL Technical Report** | `Qwen Team, Alibaba 2025，arXiv:2502.13923` | [[day03_kmeans_fasttext\|Day 03]] |
| `62` | 🔥 重点精读 | **Qwen3-VL Technical Report**（[[qwen3_vl_report\|精读笔记]]） | `Qwen Team, Alibaba, Nov 2025，arXiv:2511.21631` | [[day13_gqa_flashattn_vllm\|Day 13]] |

## 📌 Visual Grounding与空间感知（共 3 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `63` | 🔥 重点精读 | **Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection** | `Shilong Liu et al., ECCV 2024，arXiv:2303.05499` | [[day02_svm_xgboost\|Day 02]] |
| `64` | 🗂️ 按需备查 | **SAM: Segment Anything & SAM 2: Segment Anything in Images and Videos** | `Kirillov et al. (ICCV 2023，arXiv:2304.02643) / Ravi et al. (2024，arXiv:2408.00714)` | *按需备查* |
| `65` | 📖 限时速读 | **Shikra & Ferret: Refer and Ground Anything Anywhere at Any Granularity** | `Chen et al. (arXiv:2306.15195) / You et al., Apple & Columbia, ICLR 2024 (arXiv:2310.07704)` | [[day02_svm_xgboost\|Day 02]] |

## 📌 多模态数据工程与评测体系（共 7 条）

| 编号 | 执行分级 | 论文 / 技术报告 / 官方文档名称 | 出处与 arXiv 索引 | 建议排期 |
| :---: | :---: | :--- | :--- | :---: |
| `66` | 🔥 重点精读 | **The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale** | `Guilherme Penedo et al., HuggingFace, NeurIPS 2024，arXiv:2406.17557` | [[day15_llama3_qwen3_reports\|Day 15]] |
| `67` | 🔥 重点精读 | **DataComp: In Search of the Next Generation of Multimodal Datasets** | `Samir Yitzhak Gadre et al., NeurIPS 2023，arXiv:2304.14108` | [[day17_sft_lima_lora\|Day 17]] |
| `68` | 🔥 重点精读 | **ShareGPT4V: Improving Large Multi-Modal Models with Better Captions** | `Lin Chen et al., ECCV 2024，arXiv:2311.12793` | [[day04_resnet_rmsnorm\|Day 04]] |
| `69` | 🔥 重点精读 | **Data-Juicer & Data-Juicer Sandbox: A One-Stop Multimodal Data Processing System** | `Daoyuan Chen et al., Alibaba ModelScope (arXiv:2309.02033 & arXiv:2407.11784)` | [[day16_wsd_annealing_olmo2\|Day 16]] |
| `70` | 📖 限时速读 | **MMBench: Is Your Multi-Modal Model an All-around Player? & MMMU (Massive Multi-discipline Multimodal Understanding)** | `Liu et al., ECCV 2024 (arXiv:2307.06281) / Yue et al., CVPR 2024 (arXiv:2311.16502)` | [[day05_faster_rcnn_fpn_nms\|Day 05]] |
| `71` | 📖 限时速读 | **Evaluating Object Hallucination in Large Vision-Language Models (POPE) & VLMEvalKit Docs** | `Yifan Li et al., EMNLP 2023，arXiv:2305.10355 & OpenCompass VLMEvalKit` | [[day05_faster_rcnn_fpn_nms\|Day 05]] |
| `72` | 🔥 重点精读 | **SWIFT: A Scalable lightWeight Infrastructure for Fine-Tuning (ms-swift 官方技术文档与论文)** | `Yuze Zhao et al., ModelScope Team，arXiv:2408.05517 & swift.readthedocs.io (Qwen3-VL & GRPO Docs)` | [[day22_clip_siglip2\|Day 22]] |
