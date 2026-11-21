<div align="center">

<img src="./assets/logo-llama-access-control.png" width="200" alt="KAC 吉祥物：戴眼镜、挂 ACCESS CONTROL 工牌、对着笔记本电脑工作的羊驼">

# 大语言模型知识访问控制综述

**谁有权让模型说出什么？**

面向权限感知的大模型知识访问：分类体系、全链路框架与评测基线

[![论文（中文）](https://img.shields.io/badge/Paper-%E4%B8%AD%E6%96%87%E7%89%88-b31b1b.svg)](./Survey_Paper.pdf)
[![Paper (EN)](https://img.shields.io/badge/Paper-English%20PDF-b31b1b.svg)](./Survey_Paper_en_acmart.pdf)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

<sub>English version: <a href="./README.md">README.md</a></sub>

</div>

---

> **一句话概括** —— 企业级大模型必须对不同的"人"给出不同的回答。而模型的知识弥散在数十亿参数中，没有可以加锁的"数据行"。本综述给出四件事：一套共享术语（主体、受控客体、访问请求、运行上下文）、六类技术路线的分类体系、覆盖认证—授权—执行—审计的全链路框架，以及一个可比较的评测协议雏形。

---

## 目录

- [为什么需要这篇综述](#为什么需要这篇综述)
- [什么是知识访问控制](#什么是知识访问控制)
- [全链路视角](#全链路视角)
- [六类技术路线](#六类技术路线)
- [技术路线论文清单](#技术路线论文清单)
- [横向比较](#横向比较)
- [评测维度](#评测维度)
- [开放问题](#开放问题)
- [如何使用本仓库](#如何使用本仓库)
- [引用](#引用)
- [参与贡献](#参与贡献)
- [许可协议](#许可协议)

---

## 为什么需要这篇综述

传统访问控制的前提是**可寻址的客体**：一个文件、一行记录、一个字段、一个接口。大语言模型三重打破了这一前提：

1. **知识不可寻址**。事实、规则与能力纠缠在共享权重与分布式表示中，找不到可以单独加锁的单元。
2. **知识在推理时动态进入**。检索、工具调用与智能体记忆在部署之后持续注入内容，受控边界因此不断移动。
3. **披露是语义层面的**。模型可以从不复述原文而泄露受保护事实——通过改写、聚合或跨来源推理。**来源有权限，不等于衍生结果有权限**。

现有综述多聚焦大模型安全、隐私或 RAG 可信，把访问控制当作附带条目。本综述将其作为组织主线：评价任何机制，都看它**是否在模型对外表达的知识上真正执行了主体权限**、作用于哪一层基底、付出什么代价。

## 什么是知识访问控制

> **大语言模型知识访问控制，即依据访问主体的身份、角色、属性、目的与运行上下文，对模型内嵌或外部接入的知识施加差异化限制：在主体授权范围内提供知识、推理结论与任务能力，同时阻止越权披露与能力使用。**

核心任务是界定**主体**、**受控客体**、**访问请求**与**运行上下文**之间的授权关系，并在检索、推理、生成与交付各环节执行，而非不加区分地拦截敏感内容。

<div align="center">
  <img src="./assets/fig2-concept-boundary.png" width="92%" alt="知识访问控制的概念边界">
  <br>
  <sub><b>图</b>　知识访问控制与隐私保护、内容安全、机器遗忘的边界划分（论文 §2.4）。</sub>
</div>

## 全链路视角

知识访问控制不是单个过滤器，而是由**身份认证、权限授权、策略执行、行为审计**四个功能环节构成的生命周期。环节之间通过身份、策略与证据相互衔接。一个环节自身正确，并不保证端到端正确——权限变更若不能跨环节传播，系统整体仍然失效。

<div align="center">
  <img src="./assets/fig3-framework.png" width="96%" alt="知识访问控制全链路框架">
  <br>
  <sub><b>图</b>　全链路框架：主体、受控知识、控制环节与技术路线（论文 §3）。</sub>
</div>

## 六类技术路线

分类依据是**主要执行机制**，而非论文声称的应用场景。六类路线在"基底"（限制物理上落在哪里）与"执行位置"（何时生效）上不同，彼此互补而非互斥；混合系统按核心贡献归类。

| # | 技术路线 | 执行位置 | 子类 | 代表工作 |
|---|---------|---------|------|---------|
| 1 | **模型参数与表示控制** | 模型内部 | 参数控制（模块组合、专家路由、权重锁定）；表示干预（权限子空间、激活锚点、概念方向） | IFC、FlexOLMo、Policy-Masked Private Experts、SECNEURON、PERMIT、AAAC |
| 2 | **提示工程** | 输入上下文 | 权限上下文注入；指令结构化 | Role-Aware LLMs、Chain-of-Authorization、StruQ、Spotlighting、FATH、Prompt Fencing |
| 3 | **权限判别** | 独立决策模块 | 判别式决策；生成式权限推理；策略增强验证 | OrgAccess、PolicyBank、DePLOI/IBAC-DB、生成器—验证器 SQL 校验 |
| 4 | **权限条件微调** | 模型权重（训练获得） | 显式授权条件；隐式授权信号 | Contextual Candour、CoA、TDFA、LLMAC、SudoLM、sudoLLM |
| 5 | **权限感知输出控制** | 生成与交付阶段 | 生成中干预；生成后审查 | DExperts、Neurologic 解码、CARE、KELP、ARBITER、Llama Guard |
| 6 | **检索链路控制** | 外部知识链路 | 索引检索权限控制；上下文构造；衍生越权约束 | SecureRAG、PrivRAG、GAC、HoneyBee、Private-RAG、ContextGuard-RAG、OCELOT |

14 个子类的机制、代表工作与失效模式见 **[docs/taxonomy.md](./docs/taxonomy.md)**（论文 §4）。

<div align="center">
  <img src="./assets/fig1-background.png" width="92%" alt="传统访问控制为何难以迁移到 LLM">
  <br>
  <sub><b>图</b>　传统基于客体边界的访问控制为何难以迁移到 LLM，以及替代思路（论文 §1、§3）。</sub>
</div>

## 技术路线论文清单

分类体系背后的全部文献收录在 **[docs/technical-routes.zh-CN.md](./docs/technical-routes.zh-CN.md)**（English: **[docs/technical-routes.md](./docs/technical-routes.md)**）：**110 次引用**对应 **101 篇去重论文**，按路线分节，顺序与论文 §4 的引用顺序一致，每节附上正文中对应的机制示意图。

<div align="center">
  <img src="./assets/fig4-taxonomy.png" width="100%" alt="大语言模型知识访问控制技术分类">
  <br>
  <sub><b>图</b>　十四个子类及其所属路线的作用基底（论文图 4）。</sub>
</div>

| 技术路线 | 机制示意图 | 论文数 |
|---|---|---:|
| 1. 模型参数与表示控制 | [图 5](./assets/fig5-parameter-control.png) · [图 6](./assets/fig6-representation-intervention.png) | 28 |
| 2. 基于提示工程的方法 | [图 7](./assets/fig7-prompt-engineering.png) | 15 |
| 3. 基于权限判别的方法 | [图 8](./assets/fig8-authorization-decision.png) | 11 |
| 4. 权限条件微调方法 | [图 9](./assets/fig9-permission-tuning.png) | 16 |
| 5. 权限感知输出控制 | [图 10](./assets/fig10-output-control.png) | 21 |
| 6. 检索链路控制 | [图 11](./assets/fig11-rag-control.png) | 19 |

同一篇论文若在多个路线中被引用，会在各处重复出现，因此各路线的论文数之和大于去重后的总数。条目由 `reference.bib` 生成，标题、会议与链接与论文保持同步。

## 横向比较

沿**四个性能维度**（控制有效性、授权效用、对抗鲁棒性、部署效能）与**两个系统属性**（策略灵活性、审计能力），对 14 个子类做五级量表定性评分。评分反映特定部署条件下的相对强弱，不是基准测试结果。

<div align="center">
  <img src="./assets/fig-radar.png" width="78%" alt="十四个子类的雷达对比">
  <br>
  <sub><b>图</b>　子类级对比，用于支撑技术选型（论文 §4.7）。</sub>
</div>

## 评测维度

| 层次 | 维度 | 代表性度量 |
|---|---|---|
| 性能表现 | 控制有效性 | Acc、P/R/F1、FPR/FNR、AUROC、匹配准确率、泄露率、权限违反率 |
| 性能表现 | 授权效用 | 执行准确率、ROUGE-L、正确性/完整性、MMLU 能力保留、答案与上下文相关性/召回 |
| 性能表现 | 对抗鲁棒性 | 攻击成功率（ASR）及其变体、攻防条件下的拒答率与泄露率、重构与成员推断 |
| 性能表现 | 部署效能 | 额外参数、推理时延与开销、检索时延、内存占用、权限更新成本 |
| 系统属性 | 策略灵活性 | 更新与撤销机制、控制状态依赖、可控粒度 |
| 系统属性 | 审计能力 | 从身份到资源、授权依据、策略执行、披露事件的可核验证据链 |

度量定义、代表性测试床（角色标注指令、OrgAccess 变体、Spider-ACL/BIRD-ACL、基于凭证的参数化知识测试、权限过滤的医疗问答）与常见报告陷阱见 **[docs/evaluation.md](./docs/evaluation.md)**（论文 §5）。

## 开放问题

1. **受控知识边界与衍生披露** —— 参数化知识缺少稳定的可寻址单元；来源级权限约束不了聚合与推理结果。
2. **授权语义的可验证执行** —— 某一环节（策略、决策、候选操作）正确，不代表检索、推理、生成、交付全程一致。
3. **动态权限状态管理** —— 撤销需穿越会话、缓存、索引、适配器与已分发权重，各环节能力差异巨大。
4. **对抗鲁棒的执行** —— 固定角色、单轮请求与静态攻击模板，无法覆盖自适应、多轮、跨组件攻击。
5. **可比评测协议** —— 同名指标在不同研究中含义不同；协议须固定主体、客体、策略、系统边界、攻击者能力与披露判定。

## 如何使用本仓库

| 你的需求 | 从这里开始 | 下一步 |
|---|---|---|
| 初次了解问题 | [图 1](./assets/fig1-background.png) 与 [图 2](./assets/fig2-concept-boundary.png) | 论文 §1–§2 |
| 做系统设计 | [docs/taxonomy.md](./docs/taxonomy.md) | 论文 §4.7 横向比较，再用[雷达图](./assets/fig-radar.png)缩小选型范围 |
| 做评测 | [docs/evaluation.md](./docs/evaluation.md) | 论文 §5 度量定义；风险指标须与授权效用同时报告 |
| 找相关工作 | [docs/technical-routes.zh-CN.md](./docs/technical-routes.zh-CN.md) —— §4 全部引用文献 | [docs/taxonomy.md](./docs/taxonomy.md) 了解各子类的机制定位 |

```
.
├── README.md                 # 英文说明
├── README.zh-CN.md           # 本文件
├── docs/
│   ├── taxonomy.md           # 六类路线 × 十四个子类
│   ├── technical-routes.md   # §4 全部引用文献（英）
│   ├── technical-routes.zh-CN.md  # §4 全部引用文献（中）
│   └── evaluation.md         # 评测维度、度量、测试床与报告陷阱
├── assets/                   # Logo、§1–§4 插图与雷达对比图
├── Survey_Paper_en_acmart.pdf
├── Survey_Paper.pdf
├── CITATION.cff
├── CONTRIBUTING.md
└── LICENSE
```

## 引用

如果本综述或其分类体系对你有帮助，请引用：

```bibtex
@article{kacsurvey2026,
  title   = {Knowledge Access Control for Large Language Models: A Survey},
  author  = {<作者列表>},
  journal = {Manuscript},
  year    = {2026}
}
```

机器可读记录见 [CITATION.cff](./CITATION.cff)。arXiv 编号公布后将替换 `XXXX.XXXXX`。

## 参与贡献

欢迎指出错误、补充文献、提出分类调整——请先阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)，然后提交 issue 或 PR。收录标准：论文必须贡献可映射到 14 个子类之一的机制，而非仅讨论应用场景。

## 许可协议

正文与插图采用 [CC BY 4.0](./LICENSE) 许可。转载插图时请标注本综述出处。
