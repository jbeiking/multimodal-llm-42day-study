---
title: "Day 18：异步并发推理客户端：限流、超时、指数退避重试与吞吐压测"
type: daily_task
day: 18
week: 3
phase: "第三周：打造可重跑的多模态数据工程流水线"
status: 待学习
study_date: ""
qa_count: 0
has_open_doubt: false
related_project: "[[proj2_grounding_pipeline]]"
tags:
  - week3
  - daily_task
  - cr01_fused
---

# 📅 Day 18：异步并发推理客户端：限流、超时、指数退避重试与吞吐压测

**导航**：👈 上一天 [[day17_sft_lima_lora|Day 17]] ｜ [[00_HOME|🏠 总控主页]] ｜ [学习进度总览](STATUS.md)  ｜ [[00_paper_catalog|📚 72篇三级论文目录]] ｜ 下一天 👉 [[day19_dpo_simpo|Day 19]]  
**关联简历项目**：[[proj2_grounding_pipeline|📐 项目2：Grounding 全链路生产与范式优化]] 

---

## 📋 一、 今日任务与验收清单（上限 7.5 小时，有面试优先替换学习时段）

### 🎯 核心主线（项目唤醒 / 原理攻坚 / 工程实操，约 3~4h）
- [ ] 用 Python `asyncio` + `aiohttp` / `httpx` 对接模拟推理接口（或本地 mock vLLM 服务），实现信号量并发控制（Semaphore）、单请求超时、429/5xx 指数退避重试与熔断降级。
- [ ] 压测不同并发度下的每秒成功样本数（QPS）与 P50/P95/P99 延迟，识别瓶颈在磁盘 IO、图片解码、网络序列化还是推理服务排队。

### 💻 每日基础硬通货（Python / SQL / 算法手撕 + 复盘，约 1.5~2h）
- [ ] Python / SQL / 算法每日热身：手写一个带超时与重试的线程安全生产者-消费者队列。
- [ ] 隔天脱稿重做前一天出错的 1 道代码/SQL 题，确保形成肌肉记忆。

---

## 📄 二、 今日定向论文与技术文档阅读（严格按 16 重点 / 24 速读分层，约 1.5h）

> 今日无新增论文阅读任务，专注完成上述项目唤醒、工程流水线、云端实操或全真模拟面试闭环（如需查背景文献可按需翻阅 [[00_paper_catalog|72篇三级论文目录]]）。

---

## 💬 三、 今日向 AI 提问与双模型交叉核验归档

> [!tip] 双 Agent 伴学归档用法（Antigravity + Codex 通用）
> - 学完后对 Antigravity 或 Codex 说：**“Day 18 学完了，把今天的问题和答案归档到 `01_daily/day18_rlhf_instructgpt_ppo.md` 并更新 `STATUS.md`”**；
> - 归档统一署名 `[Antigravity]` / `[Codex]`；另一模型核验时仅在对应 Q&A 下追加 `#### 🔍 [Codex/Antigravity] 交叉核验与补充`，**严禁覆盖对方原文**。

- *(暂无归档问答，等待今日学习完成后由 AI 自动整理写入)*

---

## 📝 四、 今日复盘总结与面试要点提炼

- *(等待今日学习完成后由 AI 自动提炼核心收获与 30 秒面试高分答法)*
