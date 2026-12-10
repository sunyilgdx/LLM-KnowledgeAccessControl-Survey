# 技术路线 — 论文清单

《大语言模型知识访问控制：基础、框架与技术》第四章引用的全部论文：**113 次引用**、**103 篇去重文献**，按六类技术路线与十四个子类组织，并配以正文对应的机制示意图。

<p align="center">
<img src="../assets/fig4-taxonomy.png" alt="大语言模型知识访问控制技术分类" width="100%"/>
</p>

<sub><i>图 4 — 大语言模型知识访问控制技术分类</i></sub>

该图即论文图 4。图中的十四个叶节点正是下文的十四个小节，也是 §4.7 比较分析的单元。

## 目录

| 技术路线 | 子类 | 论文数 | 配图 |
|---|---|---:|---|
| [1. 模型参数与表示控制](#1-模型参数与表示控制) | 参数控制方法 · 表示干预方法 | 28 | 图 5、图 6 |
| [2. 基于提示工程的方法](#2-基于提示工程的方法) | 权限上下文注入 · 指令结构化 | 16 | 图 7 |
| [3. 基于权限判别的方法](#3-基于权限判别的方法) | 判别式权限判定 · 生成式权限推理 · 策略增强验证 | 11 | 图 8 |
| [4. 权限条件微调方法](#4-权限条件微调方法) | 显式授权条件训练 · 隐式信号触发式权限训练 | 16 | 图 9 |
| [5. 权限感知输出控制](#5-权限感知输出控制) | 生成中干预 · 生成后权限审查 | 22 | 图 10 |
| [6. 检索链路控制](#6-检索链路控制) | 索引检索权限控制 · 上下文构造控制 · 衍生越权约束控制 | 20 | 图 11 |
| [7. 综合比较](#7-综合比较) | 六维评分 | — | 图 12 |
| | **合计** | **113** | 图 4–12 |

## 阅读说明

- 路线顺序与论文一致（§4.1–§4.6），每个子类开头先给出机制示意图，随后是一段机制说明，取自正文。
- 一篇论文若在多个子类中被用作证据，会在各处重复出现，因此 113 次引用对应 103 篇去重文献；重复出现本身表示该工作跨越多个执行环节。
- 条目按正文首次引用顺序排列，而非字母序，可自上而下顺序阅读。
- 链接指向 `reference.bib` 记录的版本，条目由该文件生成，标题、会议与年份与论文保持同步。

---

## 1. 模型参数与表示控制

*论文 §4.1 · 28 次引用*

唯一不依赖外部过滤器就能约束参数化知识的方案族，也是模型需要离线运行或对外分发时的唯一选择。

### 1.1 参数控制方法 · 17 篇

<p align="center">
<img src="../assets/fig5-parameter-control.png" alt="参数控制方法示意图" width="100%"/>
</p>

<sub><i>图 5 — 参数控制方法示意图</i></sub>

把授权判定映射到模型组件或计算路径上：加载哪个模块、路由到哪些专家、锁定的参数集是否解密。文献中出现三种实现形态：模块组合、专家路由与权重锁定。

- Adapters: "Parameter-efficient transfer learning for NLP". Neil Houlsby 等. ICML 2019. [Paper](https://proceedings.mlr.press/v97/houlsby19a.html)
- LoRA: "LoRA: Low-rank adaptation of large language models". Edward J. Hu 等. ICLR 2022. [Paper](https://openreview.net/forum?id=nZeVKeeFYf9)
- PermLLM: "Permissioned LLMs: Enforcing access control in large language models". Bargav Jayaraman 等. NeurIPS 2025. [Paper](https://arxiv.org/abs/2505.22860)
- AdapterSwap: "AdapterSwap: Continuous training of LLMs with data removal and access-control guarantees". William Fleshman 与 Benjamin Van Durme. CAMLIS 2024. [Paper](https://ceur-ws.org/Vol-3920/paper12.pdf)
- AC-LoRA: "AC-LoRA: (Almost) training-free access control aware multi-modal LLMs". Lara Magdalena Lazier 等. NeurIPS 2025. [Paper](https://doi.org/10.52202/085713-1827)
- GRAM: "Modular pretraining enables access control". Ethan Roland 等. ICML 2026. [Paper](https://proceedings.mlr.press/v306/roland26a.html)
- IFC: "Information Flow Control in Machine Learning through Modular Model Architecture". Trishita Tiwari 等. USENIX Security 2024. [Paper](https://www.usenix.org/conference/usenixsecurity24/presentation/tiwari)
- Knowledge Modules: "Training plug-and-play knowledge modules with deep context distillation". Lucas Caccia 等. COLM 2025. [Paper](https://openreview.net/forum?id=ghyyHZYORi)
- Nested Least-Privilege Networks: "No more, no less: Least-privilege language models". Paulius Rauba 等. ICML 2026. [Paper](https://proceedings.mlr.press/v306/rauba26a.html)
- SecureLLM: "SecureLLM: Using Inference-time Compositionality to Build Secure Language Models". Abdulrahman Alabdulkareem 等. PrivateNLP Workshop 2026. [Paper](https://aclanthology.org/2026.privatenlp-main.3/)
- DOMBA: "DOMBA: Double model balancing for access-controlled language models via minimum-bounded aggregation". Tom Segal 等. AAAI 2025. [Paper](https://doi.org/10.1609/aaai.v39i23.34695)
- Switch Transformer: "Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity". William Fedus 等. JMLR 2022. [Paper](https://jmlr.org/papers/v23/21-0998.html)
- FlexOLMo: "FlexOLMo: Open language models for flexible data use". Weijia Shi 等. NeurIPS 2025. [Paper](https://doi.org/10.52202/085713-5530)
- Policy-Masked Private Experts: "Policy-Masked Private Experts: Auditable and Reversible Capability Access Control in Sparse MoE Models". Zhuoheng Huang 与 Mukesh Singh. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2608.06690)
- Selective Encryption: "Probabilistic selective encryption of convolutional neural networks for hierarchical services". Jinyu Tian 等. CVPR 2021. [Paper](https://openaccess.thecvf.com/content/CVPR2021/html/Tian_Probabilistic_Selective_Encryption_of_Convolutional_Neural_Networks_for_Hierarchical_Services_CVPR_2021_paper.html)
- SECNEURON: "SECNEURON: Reliable and flexible abuse control in local LLMs via hybrid neuron encryption". Zhiqiang Wang 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2506.05242)
- Public/Private Capability Split: "Toward open weight models without risks: Separating public and private capabilities in LLMs". Charbel El Feghali 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2606.21638)

### 1.2 表示干预方法 · 11 篇

<p align="center">
<img src="../assets/fig6-representation-intervention.png" alt="表示干预方法示意图" width="100%"/>
</p>

<sub><i>图 6 — 表示干预方法示意图</i></sub>

把授权状态映射为推理期隐表示的约束，通过平移、投影、门控或参考状态引导，抑制越权知识的激活与披露。

- TCAV: "Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)". Been Kim 等. ICML 2018. [Paper](https://proceedings.mlr.press/v80/kim18d.html)
- RepE: "Representation engineering: A top-down approach to AI transparency". Andy Zou 等. arXiv preprint 2023. [Paper](https://arxiv.org/abs/2310.01405)
- LEACE: "LEACE: Perfect linear concept erasure in closed form". Nora Belrose 等. NeurIPS 2023. [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d066d21c619d0a78c5b557fa3291a8f4-Abstract-Conference.html)
- PERMIT: "Permit: Permission-Aware Representation Intervention for Controlled Generation in Large Language Models". Pengcheng Sun 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.09480)
- Prototypical Networks: "Prototypical networks for few-shot learning". Jake Snell 等. NeurIPS 2017. [Paper](https://proceedings.neurips.cc/paper_files/paper/2017/hash/cb8da6767461f2812ae4290eac7cbc42-Abstract.html)
- CAA: "Steering Llama 2 via contrastive activation addition". Nina Rimsky 等. ACL 2024. [Paper](https://doi.org/10.18653/v1/2024.acl-long.828)
- AAAC: "Activation-space anchored access control for multi-class permission reasoning in large language models". Zhaopeng Zhang 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2601.13630)
- ITI: "Inference-time intervention: Eliciting truthful answers from a language model". Kenneth Li 等. NeurIPS 2023. [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/81b8390039b7302c909cb769f8b6cd93-Abstract-Conference.html)
- MEUV: "MEUV: Achieving fine-grained capability activation in large language models via mutually exclusive unlock vectors". Xin Tong 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2509.12221)
- Category-wise Steering: "Towards inference-time category-wise safety steering for large language models". Amrita Bhattacharjee 等. NeurIPS 2024 Workshops: SafeGenAI. [Paper](https://mlanthology.org/neuripsw/2024/bhattacharjee2024neuripsw-inferencetime/)
- Feature Induction: "Identifying and manipulating personality traits in LLMs through activation engineering". Rumi Allbert 等. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2412.10427)

---

## 2. 基于提示工程的方法

*论文 §4.2 · 16 次引用*

<p align="center">
<img src="../assets/fig7-prompt-engineering.png" alt="基于提示工程的方法示意图（覆盖 2.1 与 2.2）" width="100%"/>
</p>

<sub><i>图 7 — 基于提示工程的方法示意图（覆盖 2.1 与 2.2）</i></sub>

不修改权重，策略更新成本低且可用于黑盒服务；代价是执行力完全依赖模型对指令的遵循。

### 2.1 权限上下文注入 · 7 篇

把认证与授权结果写进提示本身：角色、权限等级、资源域与敏感级、披露粒度、目的以及拒绝条件。

- Role-Aware LLMs: "Role-aware language models for secure and contextualized access control in organizations". Saeed Almheiri 等. IJCNLP-AACL 2025. [Paper](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)
- PermLLM: "Permissioned LLMs: Enforcing access control in large language models". Bargav Jayaraman 等. NeurIPS 2025. [Paper](https://arxiv.org/abs/2505.22860)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura 等. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- ERP-Aware Prompting: "Context-aware secure prompt engineering for large language models using ERP metadata and role-based data constraints". Sagar Gupta 与 Chitta Ranjan Sahoo. COMSNETS 2026. [Paper](https://doi.org/10.1109/COMSNETS67989.2026.11418265)
- CoA: "Chain-of-authorization: Embedding authorization into large language models". Yang Li 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2603.22869)
- NeMo Guardrails: "NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails". Traian Rebedea 等. EMNLP 2023. [Paper](https://aclanthology.org/2023.emnlp-demo.40/)
- Encrypted Prompt: "Encrypted Prompt: Securing LLM Applications Against Unauthorized Actions". Shih-Han Chan. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2503.23250)

### 2.2 指令结构化 · 9 篇

把可信控制信息与不可信输入在结构上分离，使指令覆盖、权限冒充与访问控制绕过更难实施。

- Command Injection: "The essence of command injection attacks in web applications". Zhendong Su 与 Gary Wassermann. POPL 2006. [Paper](https://doi.org/10.1145/1111037.1111070)
- Prepared Statements: "On automated prepared statement generation to remove SQL injection vulnerabilities". Stephen Thomas 等. Information and Software Technology 2009. [Paper](https://doi.org/10.1016/j.infsof.2008.08.002)
- StruQ: "StruQ: Defending against prompt injection with structured queries". Sizhe Chen 等. USENIX Security 2025. [Paper](https://www.usenix.org/conference/usenixsecurity25/presentation/chen-sizhe)
- Spotlighting: "Defending against indirect prompt injection attacks with spotlighting". Keegan Hines 等. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2403.14720)
- AgentSecBench: "AgentSecBench: Measuring prompt injection, privacy leakage, and tool-use integrity in LLM agents". Faruk Alpay 与 Taylan Alpay. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.26269)
- HMAC: "Keying hash functions for message authentication". Mihir Bellare 等. CRYPTO 1996. [Paper](https://doi.org/10.1007/3-540-68697-5_1)
- FATH: "FATH: Authentication-based test-time defense against indirect prompt injection attacks". Jiongxiao Wang 等. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2410.21492)
- Prompt Fencing: "Prompt fencing: A cryptographic approach to establishing security boundaries in large language model prompts". Steven Peh. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2511.19727)
- PPA: "To protect the LLM agent against the prompt injection attack with polymorphic prompt". Zhilong Wang 等. DSN-S 2025. [Paper](https://doi.org/10.1109/dsn-s65789.2025.00037)

---

## 3. 基于权限判别的方法

*论文 §4.3 · 11 次引用*

<p align="center">
<img src="../assets/fig8-authorization-decision.png" alt="基于权限判别的方法示意图（覆盖 3.1 至 3.3）" width="100%"/>
</p>

<sub><i>图 8 — 基于权限判别的方法示意图（覆盖 3.1 至 3.3）</i></sub>

把“是否允许”从“生成答案”中解耦出来，因而可审计、可跨执行点复用。

### 3.1 判别式权限判定 · 3 篇

把权限、请求、客体属性、策略与上下文映射为允许／部分允许／拒绝等标签，便于阈值标定与离线评估。

- Role-Aware LLMs: "Role-aware language models for secure and contextualized access control in organizations". Saeed Almheiri 等. IJCNLP-AACL 2025. [Paper](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)
- OrgAccess: "OrgAccess: A benchmark for role based access control in organization scale LLMs". Debdeep Sanyal 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2505.19165)
- Probe-based AC: "Embarrassingly simple access control for large language models". Veronica Rammouz 等. IJCNLP-AACL 2026. [Paper](https://openreview.net/pdf?id=Re0fXzBeXH)

### 3.2 生成式权限推理 · 4 篇

由模型产出判定理由、权限建议或候选操作，再交由后续环节验证或执行。

- LLM Privacy Decisions: "Can LLMs make (personalized) access control decisions?". Friederike Groschupp 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2511.20284)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura 等. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- DB-Independent Authorization: "A Database-Independent LLM Framework for Real-Time Authorization in Retrieval-Augmented Generation". Halil Yesil 等. AAAI 2026 Workshop on Trustworthy Agentic AI. [Paper](https://openreview.net/pdf?id=gdgGCQJd9X)
- Policy-Aware Controller: "Policy-aware generative AI for safe, auditable data access governance". Shames Al Mandalawi 等. KSE 2025. [Paper](https://arxiv.org/abs/2510.23474)

### 3.3 策略增强验证 · 4 篇

以外部策略证据或独立校验强化授权结论，而不依赖生成器自身的判断。

- PolicyBank: "PolicyBank: Evolving policy understanding for evolving agents". Jihye Choi 等. ICLR Lifelong Agent Workshop 2026. [Paper](https://openreview.net/forum?id=UpebmBXKhP)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura 等. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- DePLOI: "DePLOI: Applying NL2SQL to synthesize and audit database access control". Pranav Subramaniam 与 Sanjay Krishnan. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2402.07332)
- BDI Authorization: "BDI Agent-Based Access Control Reasoning for Multimodal Retrieval-Augmented Generation". Halil Yesil 等. FLAIRS 2026. [Paper](https://doi.org/10.32473/flairs.39.1.141759)

---

## 4. 权限条件微调方法

*论文 §4.4 · 16 次引用*

<p align="center">
<img src="../assets/fig9-permission-tuning.png" alt="权限条件微调方法示意图（覆盖 4.1 与 4.2）" width="100%"/>
</p>

<sub><i>图 9 — 权限条件微调方法示意图（覆盖 4.1 与 4.2）</i></sub>

把授权信号内化进权重，模型无需被反复提醒即可按权限行事，以灵活性换取鲁棒性。

### 4.1 显式授权条件训练 · 9 篇

把角色、资源权限与规则写入监督微调、偏好优化或参数高效训练，使模型学到依赖权限的响应与授权推理能力。

- Role-Aware LLMs: "Role-aware language models for secure and contextualized access control in organizations". Saeed Almheiri 等. IJCNLP-AACL 2025. [Paper](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)
- Sensitivity-Aware SFT: "Towards sensitivity-aware language models". Dren Fazlija 等. AISTATS 2026. [Paper](https://proceedings.mlr.press/v300/fazlija26a.html)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura 等. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- Contextual Candour: "Contextual Candour: Role-Aware Graduated Disclosure for LLMs over Mixed-Sensitivity Contexts". Devansh Srivastav 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2610.28067)
- CoA: "Chain-of-authorization: Embedding authorization into large language models". Yang Li 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2603.22869)
- TDFA: "Task-driven fine-grained authorization via explainable LLM reasoning". Min Li 等. ICONIP 2026. [Paper](https://doi.org/10.1007/978-981-95-4088-4_38)
- LLMAC: "LLMAC: A global and explainable access control framework with large language model". Sharif Noor Zisad 与 Ragib Hasan. CCNC 2026. [Paper](https://doi.org/10.1109/ccnc65079.2026.11366514)
- RNR: "RNR: Teaching large language models to follow roles and rules". Kuan Wang 等. ICML 2024 Workshops: FM-Wild. [Paper](https://mlanthology.org/icmlw/2024/wang2024icmlw-rnr/)
- SteerLM: "SteerLM: Attribute conditioned SFT as an (user-steerable) alternative to RLHF". Yi Dong 等. Findings of EMNLP 2023. [Paper](https://doi.org/10.18653/v1/2023.findings-emnlp.754)

### 4.2 隐式信号触发式权限训练 · 7 篇

权限条件保持隐式——随机密钥、身份线索或特殊 token——模型学到信号到权限的映射，只有携带信号的请求才能解锁受限知识。

- SudoLM: "SudoLM: Learning access control of parametric knowledge with authorization alignment". Qin Liu 等. ACL 2025. [Paper](https://doi.org/10.18653/v1/2025.acl-long.1318)
- sudoLLM: "sudoLLM: On multi-role alignment of language models". Soumadeep Saha 等. Findings of EMNLP 2025. [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.21)
- Password-Locked Models: "Stress-testing capability elicitation with password-locked models". Ryan Greenblatt 等. NeurIPS 2024. [Paper](https://doi.org/10.52202/079017-2209)
- Locket: "Locket: Robust feature-locking technique for language models". Lipeng He 等. ACL 2026. [Paper](https://doi.org/10.18653/v1/2026.acl-long.626)
- Instructional Fingerprinting: "Instructional fingerprinting of large language models". Jiashu Xu 等. NAACL 2024. [Paper](https://doi.org/10.18653/v1/2024.naacl-long.180)
- BackdoorAlign: "BackdoorAlign: Mitigating Fine-tuning based Jailbreak Attack with Backdoor Enhanced Safety Alignment". Jiongxiao Wang 等. NeurIPS 2024. [Paper](https://doi.org/10.52202/079017-0169)
- B4G: "Backdoor4Good: Benchmarking beneficial uses of backdoors in LLMs". Yige Li 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2603.07452)

---

## 5. 权限感知输出控制

*论文 §4.5 · 22 次引用*

<p align="center">
<img src="../assets/fig10-output-control.png" alt="权限感知输出控制示意图（覆盖 5.1 与 5.2）" width="100%"/>
</p>

<sub><i>图 10 — 权限感知输出控制示意图（覆盖 5.1 与 5.2）</i></sub>

最后一道防线：假定前序环节都不可完全信任，直接检查即将输出的内容。

### 5.1 生成中干预 · 12 篇

把执行点移入响应形成过程，约束候选 token、内部表示或生成轨迹。

- PCC-SQL: "Policy-conditioned constrained decoding for column-level access control in Text-to-SQL". Ryoto Miyamoto 等. AACL 2026. [Paper](https://aclanthology.org/2026.aacl-long.239/)
- DExperts: "DExperts: Decoding-time controlled text generation with experts and anti-experts". Alisa Liu 等. ACL 2021. [Paper](https://doi.org/10.18653/v1/2021.acl-long.522)
- NeuroLogic A*esque: "NeuroLogic A*esque decoding: Constrained text generation with lookahead heuristics". Ximing Lu 等. NAACL 2022. [Paper](https://doi.org/10.18653/v1/2022.naacl-main.57)
- CBF-LLM: "CBF-LLM: Safe control for LLM alignment". Yuya Miyaoka 与 Masaki Inoue. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2408.15625)
- Anchored Decoding: "Anchored decoding: Provably reducing copyright risk for any language model". Jacqueline He 等. ICML 2026. [Paper](https://proceedings.mlr.press/v306/he26k.html)
- LiSeCo: "LiSeCo: Linear semantic control for language generation". Emily Cheng 与 Carmen Amo Alonso. TMLR 2026. [Paper](https://openreview.net/forum?id=a3o2pzZuvE)
- SCAR: "SCAR: Sparse conditioned autoencoders for concept detection and steering in LLMs". Ruben Härle 等. NeurIPS SoLaR Workshop 2024. [Paper](https://neurips.cc/virtual/2024/103293)
- DTPA: "DTPA: Dynamic token-level prefix augmentation for controllable text generation". Jiabing Yang 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2508.04047)
- CARE: "CARE: Decoding-time safety alignment via rollback and introspection intervention". Xiaomeng Hu 等. NeurIPS 2025. [Paper](https://doi.org/10.52202/085713-1706)
- PlugGuard: "PlugGuard: A streaming safeguard for large models via Latent dynamics-guided risk detection". Xiaodan Li 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2510.09694)
- COLD Decoding: "COLD decoding: Energy-based constrained text generation with Langevin dynamics". Lianhui Qin 等. NeurIPS 2022. [Paper](https://doi.org/10.52202/068431-0693)
- DLM-SWAI: "DLM-SWAI: Steering diffusion language models before they unmask". Hyeseon An 与 Yo-Sub Han. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.29626)

### 5.2 生成后权限审查 · 10 篇

在交付前依据可信身份、受保护客体属性与策略识别越权内容，然后阻断、删除、降级或重写。

- PHI Sanitization: "Towards a HIPAA compliant agentic AI system in healthcare". Subash Neupane 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2504.17669)
- OneShield Privacy Guard: "Deploying privacy guardrails for LLMs: A comparative analysis of real-world applications". Shubhi Asthana 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2501.12456)
- RedactionBench: "RedactionBench". Sean Brynjólfsson 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2606.18782)
- ARBITER: "ARBITER: AI-driven filtering for role-based access control". Michele Lorenzo 等. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2512.20535)
- Llama Guard: "Llama Guard: LLM-based input-output safeguard for human-AI conversations". Hakan Inan 等. arXiv preprint 2023. [Paper](https://arxiv.org/abs/2312.06674)
- AEGIS2.0: "AEGIS2.0: A diverse AI safety dataset and risks taxonomy for alignment of LLM guardrails". Shaona Ghosh 等. NAACL 2025. [Paper](https://doi.org/10.18653/v1/2025.naacl-long.306)
- FlexGuard: "FlexGuard: Continuous risk scoring for strictness-adaptive LLM content moderation". Zhihao Ding 等. ACL 2026. [Paper](https://doi.org/10.18653/v1/2026.acl-long.263)
- SafeGPT: "SafeGPT: Preventing data leakage and unethical outputs in enterprise LLM use". Pratyush Desai 等. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2601.06366)
- NeMo Guardrails: "NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails". Traian Rebedea 等. EMNLP 2023. [Paper](https://aclanthology.org/2023.emnlp-demo.40/)
- INTACT: "Truthful text sanitization guided by inference attacks". Ildikó Pilán 等. Applied Soft Computing 2025. [Paper](https://doi.org/10.1016/j.asoc.2025.114013)

---

## 6. 检索链路控制

*论文 §4.6 · 20 次引用*

<p align="center">
<img src="../assets/fig11-rag-control.png" alt="检索链路控制示意图（覆盖 6.1 至 6.3）" width="100%"/>
</p>

<sub><i>图 11 — 检索链路控制示意图（覆盖 6.1 至 6.3）</i></sub>

唯一能让受保护对象保留显式资源边界的路线，因此细粒度、与既有 IAM 兼容的控制在这里最现实，在其他路线则很难。

### 6.1 索引检索权限控制 · 12 篇

在文档、段落或字段进入模型上下文之前，按主体与资源权限完成过滤。

- AC-RAG (PoC): "Integrating access control with retrieval-augmented generation: A proof of concept for managing sensitive patient profiles". Bingxiang Chen 等. SAC 2025. [Paper](https://doi.org/10.1145/3672608.3707848)
- MetaRAG: "Metadata-aware RAG for Enforcing Access Control and Metadata-based Filtering: Proof of Concept and Evaluation". Bingxiang Chen 与 Toni Taipalus. RACS 2026. [Paper](https://doi.org/10.1145/3769002.3769952)
- Fed-RAG: "Policy-based access control in federated clinical question answering". Alice Chen. arXiv preprint 2024. [Paper](https://hdl.handle.net/1721.1/156813)
- IAM-PermRAG: "Permission-Aware RAG: Identity and Access Management (IAM)-Based Access Filtering in Multi-Resource Environments". Jooyoung Jeong 与 Sang-Goo Lee. IEEE Access 2025. [Paper](https://doi.org/10.1109/ACCESS.2025.3628960)
- AFR: "Authorization-First Retrieval: Enforcing Least Privilege in Multi-Agent RAG Systems". Rohith Namboothiri. TrustNLP 2026. [Paper](https://aclanthology.org/2026.trustnlp-main.15/)
- MT-Isolation: "Securing the Agent: Vendor-Neutral, Multitenant Enterprise Retrieval and Tool Use". Francisco Javier Arceo 与 Varsha Prasad Narsing. CAIS 2026. [Paper](https://arxiv.org/abs/2605.05287)
- AgentSecBench: "AgentSecBench: Measuring prompt injection, privacy leakage, and tool-use integrity in LLM agents". Faruk Alpay 与 Taylan Alpay. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.26269)
- Governed LLM Interfaces: "Governed LLM Interfaces for Enterprise Data Access: Chat-Based Querying with Policy Constraints". Sivadeep Katangoori 等. arXiv preprint 2025. [Paper](https://lajispr.org/index.php/publication/article/view/92)
- GAC: "Key-Parametrized Embeddings for Access Control in Retrieval-Augmented Generation". Théo Thuillier 等. COMPSAC 2026. [Paper](https://doi.org/10.1109/COMPSAC69091.2026.00386)
- HoneyBee: "HONEYBEE: Efficient Role-Based Access Control for Vector Databases via Dynamic Partitioning". Hongbin Zhong 等. PACMMOD 2026. [Paper](https://doi.org/10.1145/3786625)
- SecureRAG: "SecureRAG: End-to-End Secure Retrieval-Augmented Generation". Amina Bassit 与 Vishnu Naresh Boddeti. NeurIPS GenAI4Health Workshop 2025. [Paper](https://hal.cse.msu.edu/papers/securerag-end-to-end-secure-rag/)
- PrivRAG: "PrivRAG: A Privacy-Preserving Retrieval-Augmented Generation Protocol for LLM-Driven Voice Assistants". Yuan Chang 等. TrustCom 2025. [Paper](https://doi.org/10.1109/Trustcom66490.2025.00122)

### 6.2 上下文构造控制 · 4 篇

在资源授权之后，把段落、字段与表示限制在授权粒度与最小必要披露范围内。

- Private-RAG: "Private-RAG: A Privacy-Preserving Retrieval-Augmented Generation Method for Large Model Inference". Qianren Yang 等. Electronics 2026. [Paper](https://doi.org/10.3390/electronics15122567)
- ContextGuard-RAG: "ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering". Faisal Alhwikem 等. Symmetry 2026. [Paper](https://doi.org/10.3390/sym18091572)
- SICG: "Enhancing Power Enterprise Inspection and Supervision: A LoRA-Based Lightweight LLM Framework Integrating Retrieval-Augmented Generation and Prompt Engineering". Jianfeng Liu 等. Computers, Materials & Continua 2026. [Paper](https://doi.org/10.32604/cmc.2026.082804)
- SD-RAG: "SD-RAG: A Framework for Secure Selective Disclosure in Retrieval-Augmented Generation against Single-Turn Prompt-Leaking Attacks". Aiman Al Masoud 等. Expert Systems with Applications 2026. [Paper](https://doi.org/10.1016/j.eswa.2026.133154)

### 6.3 衍生越权约束控制 · 4 篇

检查检索、组合、跨组件传递与生成之后披露的信息，是否仍满足主体权限与传递约束。

- Lineage-Aware Memory Governance: "Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents". Venkata M. Sangaraju 与 Sudhir Vissa. IEEE Access 2026. [Paper](https://doi.org/10.1109/ACCESS.2026.3730363)
- ContextGuard-RAG: "ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering". Faisal Alhwikem 等. Symmetry 2026. [Paper](https://doi.org/10.3390/sym18091572)
- OCELOT: "OCELOT: Inference-Leakage Budgets for Privacy-Preserving LLM Agents". Jin Xie 与 Songze Li. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2606.12341)
- CI-RELAY: "CI-RELAY: Contextual Integrity Mediation for Privacy in LLM-based Multi-Agent Systems". Runshan Hu 等. Findings of EMNLP 2026. [Paper](https://doi.org/10.18653/2026.findings-emnlp.2421)

---

## 7. 综合比较

*论文 §4.7 · 六维评分*

十四个子类按访问控制强度、实现开销、细粒度、鲁棒性、可审计性与实用性六个维度评分，并按路线汇总。论文表 1 给出各子类的知识形态与执行属性，下图给出评分结果。

<p align="center">
<img src="../assets/fig-radar.png" alt="技术路线六维比较" width="100%"/>
</p>

<sub><i>图 12 — 技术路线六维比较</i></sub>


## 相关文档

- [技术分类](taxonomy.md) — §4 的概念结构，含机制、优势与失效模式（英文）。
- [评测图景](evaluation.md) — §5 的资源、指标与基准（英文）。
- [English version](technical-routes.md) — the same list in English.
- [KAC_Paper.pdf](../KAC_Paper.pdf) — 中文版全文；[KAC_Paper_en_acmart.pdf](../KAC_Paper_en_acmart.pdf) — 英文版全文。
- 引用信息：[CITATION.cff](../CITATION.cff)。

---

若发现文献遗漏或会议信息过期，请在论文仓库的 `reference.bib` 上提 PR；本文档由该文件重新生成。
