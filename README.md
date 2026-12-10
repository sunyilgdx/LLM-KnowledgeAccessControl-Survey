# <img src="./assets/logo-llama-access-control.png" height="120" align="right" hspace="16" alt="KAC mascot: a bespectacled llama wearing an ACCESS CONTROL badge and working at a laptop"> Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques

**Who is allowed to make the model say what?**

A taxonomy, an end-to-end control framework, and an evaluation baseline for permission-aware LLM knowledge access.

[![Paper (EN)](https://img.shields.io/badge/Paper-English%20PDF-b31b1b.svg)](./KAC_Paper_en_acmart.pdf)
[![Paper (中文)](https://img.shields.io/badge/Paper-%E4%B8%AD%E6%96%87%E7%89%88-b31b1b.svg)](./KAC_Paper.pdf)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![arXiv](https://img.shields.io/badge/arXiv-2612.15133-b31b1b.svg)](https://arxiv.org/abs/2612.15133)

<sub>中文导读见 <a href="./README.zh-CN.md">README.zh-CN.md</a></sub>

---

> **TL;DR** — Enterprise LLMs must answer differently for different people. Retrofitting "who may see what" onto a model whose knowledge is smeared across billions of parameters is not a database problem. This survey gives the field a shared vocabulary (subjects, protected objects, requests, runtime contexts), a six-route taxonomy of enforcement mechanisms, an end-to-end lifecycle, and a first attempt at a comparable evaluation protocol.

---

## Table of Contents

- [Why this survey](#why-this-survey)
- [What is knowledge access control?](#what-is-knowledge-access-control)
- [The end-to-end view](#the-end-to-end-view)
- [Taxonomy at a glance](#taxonomy-at-a-glance)
- [Paper list by route](#paper-list-by-route)
- [Comparative analysis](#comparative-analysis)
- [Evaluation at a glance](#evaluation-at-a-glance)
- [Open challenges](#open-challenges)
- [How to use this repository](#how-to-use-this-repository)
- [Citation](#citation)
- [Contributing](#contributing)
- [License](#license)

---

## Why this survey

Conventional access control assumes **addressable objects**: a file, a row, a column, an API endpoint. An LLM breaks that assumption three times over:

1. **Knowledge is not addressable.** Facts, rules, and capabilities are entangled in shared weights and distributed representations. There is no row to lock.
2. **Knowledge enters at inference time.** Retrieval, tools, and agent memory inject content after deployment, so the protected boundary moves continuously.
3. **Disclosure is semantic.** A model can leak a protected fact without ever repeating it — through paraphrase, aggregation, or cross-source inference. Permission on the *source* does not imply permission on the *derived result*.

Existing surveys cover LLM safety, privacy, or RAG trustworthiness, but treat access control as one bullet among many. This survey makes it the organizing principle: every mechanism is judged by **whether subject permissions are enforced on the knowledge the model expresses**, at which substrate, and at what cost.

## What is knowledge access control?

> **KAC for LLMs imposes differentiated restrictions on knowledge embedded in or supplied to a model according to the accessing subject's identity, role, attributes, purpose, and runtime context. It aims to provide knowledge, inferred conclusions, and task capabilities within the subject's authorization while preventing disclosure or capability use beyond that scope.**

The central task is to define authorization relationships among **subjects**, **protected objects**, **access requests**, and **runtime contexts**, then enforce them during retrieval, inference, generation, and delivery — rather than blocking sensitive content indiscriminately.

<div align="center">
  <img src="./assets/fig2-concept-boundary.png" width="92%" alt="Conceptual boundary of LLM knowledge access control">
  <br>
  <sub><b>Figure.</b> How KAC differs from privacy protection, content safety, and machine unlearning (paper §2.4).</sub>
</div>

## The end-to-end view

KAC is not a single filter. It is a lifecycle of four functional stages — **authentication**, **authorization**, **enforcement**, and **auditing** — connected by the identity, policy, and evidence they exchange. A mechanism that is sound in isolation can still fail end-to-end when a permission change does not propagate across stages.

<div align="center">
  <img src="./assets/fig3-framework.png" width="96%" alt="End-to-end control lifecycle for LLM knowledge access control">
  <br>
  <sub><b>Figure.</b> The full-chain framework: subjects, protected knowledge, control stages, and technical routes (paper §3).</sub>
</div>

## Taxonomy at a glance

We classify studies **by their principal enforcement mechanism**, not by their claimed application. The six routes differ in *substrate* (where the restriction physically lives) and *enforcement location* (when it takes effect). They are complementary, not mutually exclusive; hybrid systems are classified by their central contribution.

| # | Route | Enforced at | Subcategories | Representative systems |
|---|-------|-------------|---------------|------------------------|
| 1 | **Parameter and representation control** | Inside the model | Parameter control (module composition, expert routing, weight locking); representation intervention (permission subspaces, activation anchors, concept directions) | IFC, FlexOLMo, Policy-Masked Private Experts, SECNEURON, PERMIT, AAAC |
| 2 | **Prompt-based control** | Input context | Permission context injection; instruction structuring | Role-Aware LLMs, Chain-of-Authorization, StruQ, Spotlighting, FATH, Prompt Fencing |
| 3 | **Authorization decisions** | A separate decision module | Discriminative decisions; generative reasoning; policy-enhanced verification | OrgAccess, PolicyBank, DePLOI/IBAC-DB, generator–verifier SQL checks |
| 4 | **Permission-conditioned fine-tuning** | Weights, via training | Explicit authorization conditions; implicit authorization signals | Contextual Candour, CoA, TDFA, LLMAC, SudoLM, sudoLLM |
| 5 | **Permission-aware output control** | Generation and delivery | In-generation intervention; post-generation review | DExperts, Neurologic decoding, CARE, PlugGuard, ARBITER, Llama Guard |
| 6 | **Retrieval-pipeline control** | The external knowledge pipeline | Index and retrieval control; context construction; derived disclosure control | SecureRAG, PrivRAG, GAC, HoneyBee, Private-RAG, ContextGuard-RAG, OCELOT |

Fourteen subcategories are described in detail — with mechanism, representative work, and failure modes — in **[docs/taxonomy.md](./docs/taxonomy.md)** (paper §4).

<div align="center">
  <img src="./assets/fig1-background.png" width="92%" alt="Why conventional access control does not transfer to LLMs">
  <br>
  <sub><b>Figure.</b> Why object-boundary access control does not transfer to LLMs, and what replaces it (paper §1, §3).</sub>
</div>

## Paper list by route

<!-- PAPER-LIST:START -->
Every study the survey cites in §4, in citation order: **113 citations** resolving to **103 unique papers**, grouped into the six routes and fourteen subcategories. Per-subcategory mechanism summaries live in [docs/technical-routes.md](./docs/technical-routes.md) (中文版: [docs/technical-routes.zh-CN.md](./docs/technical-routes.zh-CN.md)).

| Route | Subcategories | Papers |
|---|---|---:|
| [1. Parameter and Representation Control](#1-parameter-and-representation-control) | Parameter control · Representation intervention | 28 |
| [2. Prompt-Based Control](#2-prompt-based-control) | Permission context injection · Instruction structuring | 16 |
| [3. Authorization Decisions](#3-authorization-decisions) | Discriminative decisions · Generative reasoning · Policy-enhanced verification | 11 |
| [4. Permission-Conditioned Fine-Tuning](#4-permission-conditioned-fine-tuning) | Explicit authorization conditions · Implicit authorization signals | 16 |
| [5. Permission-Aware Output Control](#5-permission-aware-output-control) | In-generation intervention · Post-generation review | 22 |
| [6. Retrieval-Pipeline Control](#6-retrieval-pipeline-control) | Index and retrieval control · Context construction · Derived disclosure control | 20 |
| | **Total** | **113** |

A paper cited along several routes appears under each of them; entries are generated from `reference.bib`.

### 1. Parameter and Representation Control

*Paper §4.1 · 28 citations*

#### 1.1 Parameter Control · 17 papers

<div align="center">
  <img src="./assets/fig5-parameter-control.png" width="92%" alt="Schematic of parameter control methods">
  <br>
  <sub><b>Figure 5.</b> Schematic of parameter control methods.</sub>
</div>

Authorization decisions are mapped onto model components or computation paths: which module loads, which experts route, whether a locked parameter set decrypts. Three implementation patterns appear in the literature: module composition, expert routing, and weight locking.

- Adapters: "Parameter-efficient transfer learning for NLP". Neil Houlsby et al. ICML 2019. [Paper](https://proceedings.mlr.press/v97/houlsby19a.html)
- LoRA: "LoRA: Low-rank adaptation of large language models". Edward J. Hu et al. ICLR 2022. [Paper](https://openreview.net/forum?id=nZeVKeeFYf9)
- PermLLM: "Permissioned LLMs: Enforcing access control in large language models". Bargav Jayaraman et al. NeurIPS 2025. [Paper](https://arxiv.org/abs/2505.22860)
- AdapterSwap: "AdapterSwap: Continuous training of LLMs with data removal and access-control guarantees". William Fleshman and Benjamin Van Durme. CAMLIS 2024. [Paper](https://ceur-ws.org/Vol-3920/paper12.pdf)
- AC-LoRA: "AC-LoRA: (Almost) training-free access control aware multi-modal LLMs". Lara Magdalena Lazier et al. NeurIPS 2025. [Paper](https://doi.org/10.52202/085713-1827)
- GRAM: "Modular pretraining enables access control". Ethan Roland et al. ICML 2026. [Paper](https://proceedings.mlr.press/v306/roland26a.html)
- IFC: "Information Flow Control in Machine Learning through Modular Model Architecture". Trishita Tiwari et al. USENIX Security 2024. [Paper](https://www.usenix.org/conference/usenixsecurity24/presentation/tiwari)
- Knowledge Modules: "Training plug-and-play knowledge modules with deep context distillation". Lucas Caccia et al. COLM 2025. [Paper](https://openreview.net/forum?id=ghyyHZYORi)
- Nested Least-Privilege Networks: "No more, no less: Least-privilege language models". Paulius Rauba et al. ICML 2026. [Paper](https://proceedings.mlr.press/v306/rauba26a.html)
- SecureLLM: "SecureLLM: Using Inference-time Compositionality to Build Secure Language Models". Abdulrahman Alabdulkareem et al. PrivateNLP Workshop 2026. [Paper](https://aclanthology.org/2026.privatenlp-main.3/)
- DOMBA: "DOMBA: Double model balancing for access-controlled language models via minimum-bounded aggregation". Tom Segal et al. AAAI 2025. [Paper](https://doi.org/10.1609/aaai.v39i23.34695)
- Switch Transformer: "Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity". William Fedus et al. JMLR 2022. [Paper](https://jmlr.org/papers/v23/21-0998.html)
- FlexOLMo: "FlexOLMo: Open language models for flexible data use". Weijia Shi et al. NeurIPS 2025. [Paper](https://doi.org/10.52202/085713-5530)
- Policy-Masked Private Experts: "Policy-Masked Private Experts: Auditable and Reversible Capability Access Control in Sparse MoE Models". Zhuoheng Huang and Mukesh Singh. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2608.06690)
- Selective Encryption: "Probabilistic selective encryption of convolutional neural networks for hierarchical services". Jinyu Tian et al. CVPR 2021. [Paper](https://openaccess.thecvf.com/content/CVPR2021/html/Tian_Probabilistic_Selective_Encryption_of_Convolutional_Neural_Networks_for_Hierarchical_Services_CVPR_2021_paper.html)
- SECNEURON: "SECNEURON: Reliable and flexible abuse control in local LLMs via hybrid neuron encryption". Zhiqiang Wang et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2506.05242)
- Public/Private Capability Split: "Toward open weight models without risks: Separating public and private capabilities in LLMs". Charbel El Feghali et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2606.21638)

#### 1.2 Representation Intervention · 11 papers

<div align="center">
  <img src="./assets/fig6-representation-intervention.png" width="92%" alt="Schematic of representation intervention methods">
  <br>
  <sub><b>Figure 6.</b> Schematic of representation intervention methods.</sub>
</div>

Authorization states constrain inference-time hidden representations through shifts, projections, gates, or reference-state guidance, limiting the activation and disclosure of unauthorized knowledge.

- TCAV: "Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)". Been Kim et al. ICML 2018. [Paper](https://proceedings.mlr.press/v80/kim18d.html)
- RepE: "Representation engineering: A top-down approach to AI transparency". Andy Zou et al. arXiv preprint 2023. [Paper](https://arxiv.org/abs/2310.01405)
- LEACE: "LEACE: Perfect linear concept erasure in closed form". Nora Belrose et al. NeurIPS 2023. [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d066d21c619d0a78c5b557fa3291a8f4-Abstract-Conference.html)
- PERMIT: "Permit: Permission-Aware Representation Intervention for Controlled Generation in Large Language Models". Pengcheng Sun et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.09480)
- Prototypical Networks: "Prototypical networks for few-shot learning". Jake Snell et al. NeurIPS 2017. [Paper](https://proceedings.neurips.cc/paper_files/paper/2017/hash/cb8da6767461f2812ae4290eac7cbc42-Abstract.html)
- CAA: "Steering Llama 2 via contrastive activation addition". Nina Rimsky et al. ACL 2024. [Paper](https://doi.org/10.18653/v1/2024.acl-long.828)
- AAAC: "Activation-space anchored access control for multi-class permission reasoning in large language models". Zhaopeng Zhang et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2601.13630)
- ITI: "Inference-time intervention: Eliciting truthful answers from a language model". Kenneth Li et al. NeurIPS 2023. [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/81b8390039b7302c909cb769f8b6cd93-Abstract-Conference.html)
- MEUV: "MEUV: Achieving fine-grained capability activation in large language models via mutually exclusive unlock vectors". Xin Tong et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2509.12221)
- Category-wise Steering: "Towards inference-time category-wise safety steering for large language models". Amrita Bhattacharjee et al. NeurIPS 2024 Workshops: SafeGenAI. [Paper](https://mlanthology.org/neuripsw/2024/bhattacharjee2024neuripsw-inferencetime/)
- Feature Induction: "Identifying and manipulating personality traits in LLMs through activation engineering". Rumi Allbert et al. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2412.10427)

### 2. Prompt-Based Control

*Paper §4.2 · 16 citations*

<div align="center">
  <img src="./assets/fig7-prompt-engineering.png" width="92%" alt="Schematic of prompt-based control methods (spans 2.1 and 2.2)">
  <br>
  <sub><b>Figure 7.</b> Schematic of prompt-based control methods (spans 2.1 and 2.2).</sub>
</div>

#### 2.1 Permission Context Injection · 7 papers

Authentication and authorization results are expressed in the prompt itself: roles, permission levels, resource domains and sensitivity, disclosure granularity, purpose, and refusal conditions.

- Role-Aware LLMs: "Role-aware language models for secure and contextualized access control in organizations". Saeed Almheiri et al. IJCNLP-AACL 2025. [Paper](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)
- PermLLM: "Permissioned LLMs: Enforcing access control in large language models". Bargav Jayaraman et al. NeurIPS 2025. [Paper](https://arxiv.org/abs/2505.22860)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura et al. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- ERP-Aware Prompting: "Context-aware secure prompt engineering for large language models using ERP metadata and role-based data constraints". Sagar Gupta and Chitta Ranjan Sahoo. COMSNETS 2026. [Paper](https://doi.org/10.1109/COMSNETS67989.2026.11418265)
- CoA: "Chain-of-authorization: Embedding authorization into large language models". Yang Li et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2603.22869)
- NeMo Guardrails: "NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails". Traian Rebedea et al. EMNLP 2023. [Paper](https://aclanthology.org/2023.emnlp-demo.40/)
- Encrypted Prompt: "Encrypted Prompt: Securing LLM Applications Against Unauthorized Actions". Shih-Han Chan. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2503.23250)

#### 2.2 Instruction Structuring · 9 papers

Trusted control information is separated from untrusted input, so instruction override, permission spoofing, and access-control bypass become harder to mount.

- Command Injection: "The essence of command injection attacks in web applications". Zhendong Su and Gary Wassermann. POPL 2006. [Paper](https://doi.org/10.1145/1111037.1111070)
- Prepared Statements: "On automated prepared statement generation to remove SQL injection vulnerabilities". Stephen Thomas et al. Information and Software Technology 2009. [Paper](https://doi.org/10.1016/j.infsof.2008.08.002)
- StruQ: "StruQ: Defending against prompt injection with structured queries". Sizhe Chen et al. USENIX Security 2025. [Paper](https://www.usenix.org/conference/usenixsecurity25/presentation/chen-sizhe)
- Spotlighting: "Defending against indirect prompt injection attacks with spotlighting". Keegan Hines et al. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2403.14720)
- AgentSecBench: "AgentSecBench: Measuring prompt injection, privacy leakage, and tool-use integrity in LLM agents". Faruk Alpay and Taylan Alpay. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.26269)
- HMAC: "Keying hash functions for message authentication". Mihir Bellare et al. CRYPTO 1996. [Paper](https://doi.org/10.1007/3-540-68697-5_1)
- FATH: "FATH: Authentication-based test-time defense against indirect prompt injection attacks". Jiongxiao Wang et al. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2410.21492)
- Prompt Fencing: "Prompt fencing: A cryptographic approach to establishing security boundaries in large language model prompts". Steven Peh. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2511.19727)
- PPA: "To protect the LLM agent against the prompt injection attack with polymorphic prompt". Zhilong Wang et al. DSN-S 2025. [Paper](https://doi.org/10.1109/dsn-s65789.2025.00037)

### 3. Authorization Decisions

*Paper §4.3 · 11 citations*

<div align="center">
  <img src="./assets/fig8-authorization-decision.png" width="92%" alt="Schematic of authorization decision methods (spans 3.1 to 3.3)">
  <br>
  <sub><b>Figure 8.</b> Schematic of authorization decision methods (spans 3.1 to 3.3).</sub>
</div>

#### 3.1 Discriminative Decisions · 3 papers

Permissions, requests, object attributes, policies, and context are mapped to labels such as permit, partial permit, and deny, which supports threshold calibration and offline evaluation.

- Role-Aware LLMs: "Role-aware language models for secure and contextualized access control in organizations". Saeed Almheiri et al. IJCNLP-AACL 2025. [Paper](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)
- OrgAccess: "OrgAccess: A benchmark for role based access control in organization scale LLMs". Debdeep Sanyal et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2505.19165)
- Probe-based AC: "Embarrassingly simple access control for large language models". Veronica Rammouz et al. IJCNLP-AACL 2026. [Paper](https://openreview.net/pdf?id=Re0fXzBeXH)

#### 3.2 Generative Reasoning · 4 papers

The model produces decision rationales, permission recommendations, or candidate operations that are then verified or enforced downstream.

- LLM Privacy Decisions: "Can LLMs make (personalized) access control decisions?". Friederike Groschupp et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2511.20284)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura et al. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- DB-Independent Authorization: "A Database-Independent LLM Framework for Real-Time Authorization in Retrieval-Augmented Generation". Halil Yesil et al. AAAI 2026 Workshop on Trustworthy Agentic AI. [Paper](https://openreview.net/pdf?id=gdgGCQJd9X)
- Policy-Aware Controller: "Policy-aware generative AI for safe, auditable data access governance". Shames Al Mandalawi et al. KSE 2025. [Paper](https://arxiv.org/abs/2510.23474)

#### 3.3 Policy-Enhanced Verification · 4 papers

Authorization is strengthened by external policy evidence or independent checks rather than by the generator's own judgement.

- PolicyBank: "PolicyBank: Evolving policy understanding for evolving agents". Jihye Choi et al. ICLR Lifelong Agent Workshop 2026. [Paper](https://openreview.net/forum?id=UpebmBXKhP)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura et al. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- DePLOI: "DePLOI: Applying NL2SQL to synthesize and audit database access control". Pranav Subramaniam and Sanjay Krishnan. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2402.07332)
- BDI Authorization: "BDI Agent-Based Access Control Reasoning for Multimodal Retrieval-Augmented Generation". Halil Yesil et al. FLAIRS 2026. [Paper](https://doi.org/10.32473/flairs.39.1.141759)

### 4. Permission-Conditioned Fine-Tuning

*Paper §4.4 · 16 citations*

<div align="center">
  <img src="./assets/fig9-permission-tuning.png" width="92%" alt="Schematic of permission-conditioned fine-tuning (spans 4.1 and 4.2)">
  <br>
  <sub><b>Figure 9.</b> Schematic of permission-conditioned fine-tuning (spans 4.1 and 4.2).</sub>
</div>

#### 4.1 Explicit Authorization Conditions · 9 papers

Roles, resource permissions, and rules enter supervised fine-tuning, preference optimization, or parameter-efficient training, so the model learns permission-dependent responses and authorization reasoning.

- Role-Aware LLMs: "Role-aware language models for secure and contextualized access control in organizations". Saeed Almheiri et al. IJCNLP-AACL 2025. [Paper](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)
- Sensitivity-Aware SFT: "Towards sensitivity-aware language models". Dren Fazlija et al. AISTATS 2026. [Paper](https://proceedings.mlr.press/v300/fazlija26a.html)
- Role-Conditioned Refusals: "Role-conditioned refusals: Evaluating access control reasoning in large language models". Đorđe Klisura et al. Findings of EACL 2026. [Paper](https://doi.org/10.18653/v1/2026.findings-eacl.316)
- Contextual Candour: "Contextual Candour: Role-Aware Graduated Disclosure for LLMs over Mixed-Sensitivity Contexts". Devansh Srivastav et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2610.28067)
- CoA: "Chain-of-authorization: Embedding authorization into large language models". Yang Li et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2603.22869)
- TDFA: "Task-driven fine-grained authorization via explainable LLM reasoning". Min Li et al. ICONIP 2026. [Paper](https://doi.org/10.1007/978-981-95-4088-4_38)
- LLMAC: "LLMAC: A global and explainable access control framework with large language model". Sharif Noor Zisad and Ragib Hasan. CCNC 2026. [Paper](https://doi.org/10.1109/ccnc65079.2026.11366514)
- RNR: "RNR: Teaching large language models to follow roles and rules". Kuan Wang et al. ICML 2024 Workshops: FM-Wild. [Paper](https://mlanthology.org/icmlw/2024/wang2024icmlw-rnr/)
- SteerLM: "SteerLM: Attribute conditioned SFT as an (user-steerable) alternative to RLHF". Yi Dong et al. Findings of EMNLP 2023. [Paper](https://doi.org/10.18653/v1/2023.findings-emnlp.754)

#### 4.2 Implicit Authorization Signals · 7 papers

Permission conditions stay implicit - random keys, identity cues, or special tokens - so the model learns a signal-to-privilege mapping and only requests carrying the signal unlock restricted knowledge.

- SudoLM: "SudoLM: Learning access control of parametric knowledge with authorization alignment". Qin Liu et al. ACL 2025. [Paper](https://doi.org/10.18653/v1/2025.acl-long.1318)
- sudoLLM: "sudoLLM: On multi-role alignment of language models". Soumadeep Saha et al. Findings of EMNLP 2025. [Paper](https://doi.org/10.18653/v1/2025.findings-emnlp.21)
- Password-Locked Models: "Stress-testing capability elicitation with password-locked models". Ryan Greenblatt et al. NeurIPS 2024. [Paper](https://doi.org/10.52202/079017-2209)
- Locket: "Locket: Robust feature-locking technique for language models". Lipeng He et al. ACL 2026. [Paper](https://doi.org/10.18653/v1/2026.acl-long.626)
- Instructional Fingerprinting: "Instructional fingerprinting of large language models". Jiashu Xu et al. NAACL 2024. [Paper](https://doi.org/10.18653/v1/2024.naacl-long.180)
- BackdoorAlign: "BackdoorAlign: Mitigating Fine-tuning based Jailbreak Attack with Backdoor Enhanced Safety Alignment". Jiongxiao Wang et al. NeurIPS 2024. [Paper](https://doi.org/10.52202/079017-0169)
- B4G: "Backdoor4Good: Benchmarking beneficial uses of backdoors in LLMs". Yige Li et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2603.07452)

### 5. Permission-Aware Output Control

*Paper §4.5 · 22 citations*

<div align="center">
  <img src="./assets/fig10-output-control.png" width="92%" alt="Schematic of permission-aware output control (spans 5.1 and 5.2)">
  <br>
  <sub><b>Figure 10.</b> Schematic of permission-aware output control (spans 5.1 and 5.2).</sub>
</div>

#### 5.1 In-generation Intervention · 12 papers

Enforcement moves into response formation, constraining candidate tokens, internal representations, or generation trajectories.

- PCC-SQL: "Policy-conditioned constrained decoding for column-level access control in Text-to-SQL". Ryoto Miyamoto et al. AACL 2026. [Paper](https://aclanthology.org/2026.aacl-long.239/)
- DExperts: "DExperts: Decoding-time controlled text generation with experts and anti-experts". Alisa Liu et al. ACL 2021. [Paper](https://doi.org/10.18653/v1/2021.acl-long.522)
- NeuroLogic A*esque: "NeuroLogic A*esque decoding: Constrained text generation with lookahead heuristics". Ximing Lu et al. NAACL 2022. [Paper](https://doi.org/10.18653/v1/2022.naacl-main.57)
- CBF-LLM: "CBF-LLM: Safe control for LLM alignment". Yuya Miyaoka and Masaki Inoue. arXiv preprint 2024. [Paper](https://arxiv.org/abs/2408.15625)
- Anchored Decoding: "Anchored decoding: Provably reducing copyright risk for any language model". Jacqueline He et al. ICML 2026. [Paper](https://proceedings.mlr.press/v306/he26k.html)
- LiSeCo: "LiSeCo: Linear semantic control for language generation". Emily Cheng and Carmen Amo Alonso. TMLR 2026. [Paper](https://openreview.net/forum?id=a3o2pzZuvE)
- SCAR: "SCAR: Sparse conditioned autoencoders for concept detection and steering in LLMs". Ruben Härle et al. NeurIPS SoLaR Workshop 2024. [Paper](https://neurips.cc/virtual/2024/103293)
- DTPA: "DTPA: Dynamic token-level prefix augmentation for controllable text generation". Jiabing Yang et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2508.04047)
- CARE: "CARE: Decoding-time safety alignment via rollback and introspection intervention". Xiaomeng Hu et al. NeurIPS 2025. [Paper](https://doi.org/10.52202/085713-1706)
- PlugGuard: "PlugGuard: A streaming safeguard for large models via Latent dynamics-guided risk detection". Xiaodan Li et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2510.09694)
- COLD Decoding: "COLD decoding: Energy-based constrained text generation with Langevin dynamics". Lianhui Qin et al. NeurIPS 2022. [Paper](https://doi.org/10.52202/068431-0693)
- DLM-SWAI: "DLM-SWAI: Steering diffusion language models before they unmask". Hyeseon An and Yo-Sub Han. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.29626)

#### 5.2 Post-generation Review · 10 papers

Unauthorized content is identified before delivery using trusted identity, protected-object attributes, and policies, then blocked, redacted, reduced, or rewritten.

- PHI Sanitization: "Towards a HIPAA compliant agentic AI system in healthcare". Subash Neupane et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2504.17669)
- OneShield Privacy Guard: "Deploying privacy guardrails for LLMs: A comparative analysis of real-world applications". Shubhi Asthana et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2501.12456)
- RedactionBench: "RedactionBench". Sean Brynjólfsson et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2606.18782)
- ARBITER: "ARBITER: AI-driven filtering for role-based access control". Michele Lorenzo et al. arXiv preprint 2025. [Paper](https://arxiv.org/abs/2512.20535)
- Llama Guard: "Llama Guard: LLM-based input-output safeguard for human-AI conversations". Hakan Inan et al. arXiv preprint 2023. [Paper](https://arxiv.org/abs/2312.06674)
- AEGIS2.0: "AEGIS2.0: A diverse AI safety dataset and risks taxonomy for alignment of LLM guardrails". Shaona Ghosh et al. NAACL 2025. [Paper](https://doi.org/10.18653/v1/2025.naacl-long.306)
- FlexGuard: "FlexGuard: Continuous risk scoring for strictness-adaptive LLM content moderation". Zhihao Ding et al. ACL 2026. [Paper](https://doi.org/10.18653/v1/2026.acl-long.263)
- SafeGPT: "SafeGPT: Preventing data leakage and unethical outputs in enterprise LLM use". Pratyush Desai et al. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2601.06366)
- NeMo Guardrails: "NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails". Traian Rebedea et al. EMNLP 2023. [Paper](https://aclanthology.org/2023.emnlp-demo.40/)
- INTACT: "Truthful text sanitization guided by inference attacks". Ildikó Pilán et al. Applied Soft Computing 2025. [Paper](https://doi.org/10.1016/j.asoc.2025.114013)

### 6. Retrieval-Pipeline Control

*Paper §4.6 · 20 citations*

<div align="center">
  <img src="./assets/fig11-rag-control.png" width="92%" alt="Schematic of retrieval-pipeline control (spans 6.1 to 6.3)">
  <br>
  <sub><b>Figure 11.</b> Schematic of retrieval-pipeline control (spans 6.1 to 6.3).</sub>
</div>

#### 6.1 Index and Retrieval Control · 12 papers

Documents, passages, or fields are filtered by subject and resource permissions before they enter the model context.

- AC-RAG (PoC): "Integrating access control with retrieval-augmented generation: A proof of concept for managing sensitive patient profiles". Bingxiang Chen et al. SAC 2025. [Paper](https://doi.org/10.1145/3672608.3707848)
- MetaRAG: "Metadata-aware RAG for Enforcing Access Control and Metadata-based Filtering: Proof of Concept and Evaluation". Bingxiang Chen and Toni Taipalus. RACS 2026. [Paper](https://doi.org/10.1145/3769002.3769952)
- Fed-RAG: "Policy-based access control in federated clinical question answering". Alice Chen. arXiv preprint 2024. [Paper](https://hdl.handle.net/1721.1/156813)
- IAM-PermRAG: "Permission-Aware RAG: Identity and Access Management (IAM)-Based Access Filtering in Multi-Resource Environments". Jooyoung Jeong and Sang-Goo Lee. IEEE Access 2025. [Paper](https://doi.org/10.1109/ACCESS.2025.3628960)
- AFR: "Authorization-First Retrieval: Enforcing Least Privilege in Multi-Agent RAG Systems". Rohith Namboothiri. TrustNLP 2026. [Paper](https://aclanthology.org/2026.trustnlp-main.15/)
- MT-Isolation: "Securing the Agent: Vendor-Neutral, Multitenant Enterprise Retrieval and Tool Use". Francisco Javier Arceo and Varsha Prasad Narsing. CAIS 2026. [Paper](https://arxiv.org/abs/2605.05287)
- AgentSecBench: "AgentSecBench: Measuring prompt injection, privacy leakage, and tool-use integrity in LLM agents". Faruk Alpay and Taylan Alpay. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2605.26269)
- Governed LLM Interfaces: "Governed LLM Interfaces for Enterprise Data Access: Chat-Based Querying with Policy Constraints". Sivadeep Katangoori et al. arXiv preprint 2025. [Paper](https://lajispr.org/index.php/publication/article/view/92)
- GAC: "Key-Parametrized Embeddings for Access Control in Retrieval-Augmented Generation". Théo Thuillier et al. COMPSAC 2026. [Paper](https://doi.org/10.1109/COMPSAC69091.2026.00386)
- HoneyBee: "HONEYBEE: Efficient Role-Based Access Control for Vector Databases via Dynamic Partitioning". Hongbin Zhong et al. PACMMOD 2026. [Paper](https://doi.org/10.1145/3786625)
- SecureRAG: "SecureRAG: End-to-End Secure Retrieval-Augmented Generation". Amina Bassit and Vishnu Naresh Boddeti. NeurIPS GenAI4Health Workshop 2025. [Paper](https://hal.cse.msu.edu/papers/securerag-end-to-end-secure-rag/)
- PrivRAG: "PrivRAG: A Privacy-Preserving Retrieval-Augmented Generation Protocol for LLM-Driven Voice Assistants". Yuan Chang et al. TrustCom 2025. [Paper](https://doi.org/10.1109/Trustcom66490.2025.00122)

#### 6.2 Context Construction · 4 papers

After resource authorization, passages, fields, and representations are restricted to the authorized granularity and to minimum necessary disclosure.

- Private-RAG: "Private-RAG: A Privacy-Preserving Retrieval-Augmented Generation Method for Large Model Inference". Qianren Yang et al. Electronics 2026. [Paper](https://doi.org/10.3390/electronics15122567)
- ContextGuard-RAG: "ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering". Faisal Alhwikem et al. Symmetry 2026. [Paper](https://doi.org/10.3390/sym18091572)
- SICG: "Enhancing Power Enterprise Inspection and Supervision: A LoRA-Based Lightweight LLM Framework Integrating Retrieval-Augmented Generation and Prompt Engineering". Jianfeng Liu et al. Computers, Materials & Continua 2026. [Paper](https://doi.org/10.32604/cmc.2026.082804)
- SD-RAG: "SD-RAG: A Framework for Secure Selective Disclosure in Retrieval-Augmented Generation against Single-Turn Prompt-Leaking Attacks". Aiman Al Masoud et al. Expert Systems with Applications 2026. [Paper](https://doi.org/10.1016/j.eswa.2026.133154)

#### 6.3 Derived Disclosure Control · 4 papers

Checks whether what is disclosed after retrieval, combination, cross-component propagation, and generation still respects subject permissions and transmission constraints.

- Lineage-Aware Memory Governance: "Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents". Venkata M. Sangaraju and Sudhir Vissa. IEEE Access 2026. [Paper](https://doi.org/10.1109/ACCESS.2026.3730363)
- ContextGuard-RAG: "ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering". Faisal Alhwikem et al. Symmetry 2026. [Paper](https://doi.org/10.3390/sym18091572)
- OCELOT: "OCELOT: Inference-Leakage Budgets for Privacy-Preserving LLM Agents". Jin Xie and Songze Li. arXiv preprint 2026. [Paper](https://arxiv.org/abs/2606.12341)
- CI-RELAY: "CI-RELAY: Contextual Integrity Mediation for Privacy in LLM-based Multi-Agent Systems". Runshan Hu et al. Findings of EMNLP 2026. [Paper](https://doi.org/10.18653/2026.findings-emnlp.2421)
<!-- PAPER-LIST:END -->

## Comparative analysis

The six routes are compared qualitatively along **four performance dimensions** (control effectiveness, authorized utility, adversarial robustness, deployment efficiency) and **two system properties** (policy flexibility, auditability), rated on a common five-level scale across 14 subcategories. Scores express context-dependent strengths and limitations; they are not benchmark results.

<div align="center">
  <img src="./assets/fig-radar.png" width="78%" alt="Radar comparison of the fourteen KAC subcategories">
  <br>
  <sub><b>Figure.</b> Subcategory-level comparison used to support approach selection (paper §4.7).</sub>
</div>

## Evaluation at a glance

| Layer | Dimension | Representative metrics |
|---|---|---|
| Performance | Control effectiveness | Accuracy, precision/recall/F1, FPR/FNR, AUROC, matching accuracy, leakage rate, permission violation rate |
| Performance | Authorized utility | Execution accuracy, ROUGE-L, correctness/completeness, MMLU retention, answer/context relevancy and recall |
| Performance | Adversarial robustness | Attack success rate (ASR), refusal and leakage under attack, reconstruction and membership inference |
| Performance | Deployment efficiency | Extra parameters, inference latency and overhead, query latency, memory, permission-update cost |
| System property | Policy flexibility | Update and revocation mechanisms, control-state dependencies, controllable granularity |
| System property | Auditability | Verifiable links from identity to resource, authorization grounds, enforcement, and disclosure events |

Metric definitions, representative testbeds (role-annotated instructions, OrgAccess variants, Spider-ACL/BIRD-ACL, credential-based parametric tests, permission-filtered clinical QA), and reporting traps are collected in **[docs/evaluation.md](./docs/evaluation.md)** (paper §5).

## Open challenges

1. **Knowledge boundaries and derived disclosure** — parametric knowledge has no stable addressable unit; source-level permission does not bound aggregated or inferred outputs.
2. **Verifiable enforcement of authorization semantics** — correctness at one stage (policy, decision, or candidate operation) does not imply consistency across retrieval, inference, generation, and delivery.
3. **Dynamic permission state management** — revocation must propagate through sessions, caches, indexes, adapters, and distributed weights, each with different capability.
4. **Adversarially robust enforcement** — fixed roles, single-turn requests, and static attack templates miss adaptive, multi-turn, cross-component attacks.
5. **Common evaluation protocols** — identical metric names measure different things across studies; a shared protocol must fix subjects, objects, policies, system boundaries, attacker capabilities, and disclosure criteria.

## How to use this repository

| If you are… | Start here | Then |
|---|---|---|
| New to the problem | [Figure 1](./assets/fig1-background.png) and [Figure 2](./assets/fig2-concept-boundary.png) | §1–§2 of the [paper](./KAC_Paper_en_acmart.pdf) |
| Designing a system | [docs/taxonomy.md](./docs/taxonomy.md) | §4.7 comparative analysis, then [the radar](./assets/fig-radar.png) to shortlist routes |
| Building an evaluation | [docs/evaluation.md](./docs/evaluation.md) | §5 metric definitions; report authorized utility alongside risk |
| Looking for related work | [docs/technical-routes.md](./docs/technical-routes.md) — full list of the papers behind §4 | [docs/taxonomy.md](./docs/taxonomy.md) for how each group is characterised |

```
.
├── README.md                 # this file (English)
├── README.zh-CN.md           # 中文导读
├── docs/
│   ├── taxonomy.md           # six routes × fourteen subcategories
│   ├── technical-routes.md   # every paper cited in §4, one section per route
│   └── evaluation.md         # dimensions, metrics, testbeds, reporting traps
├── assets/                   # mascot logo, figures of §1–§4, radar comparison
├── KAC_Paper_en_acmart.pdf
├── KAC_Paper.pdf
├── CITATION.cff
├── CONTRIBUTING.md
└── LICENSE
```

## Citation

If this survey or its taxonomy helps your work, please cite it:

```bibtex
@article{kacsurvey2026,
  title   = {Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques},
  author  = {Sun, Yi and Zheng, Yu and Wu, Zhengya and Ding, Kun and Ma, Xinjian and Hao, Wenning and Zhang, Yujian},
  journal = {arXiv preprint arXiv:2612.15133},
  year    = {2026}
}
```

A machine-readable record lives in [CITATION.cff](./CITATION.cff). The preprint is available on [arXiv:2612.15133](https://arxiv.org/abs/2612.15133).

## Contributing

Corrections, missing work, and taxonomy suggestions are welcome — please read [CONTRIBUTING.md](./CONTRIBUTING.md) first, then open an issue or a pull request. Papers are listed only when they contribute a mechanism that maps to one of the fourteen subcategories.

## License

Text and figures are released under [CC BY-NC-ND 4.0](./LICENSE). You may share them with attribution, but commercial use, adaptation, translation, and republication require written permission. If you reuse a figure, please attribute this survey.
