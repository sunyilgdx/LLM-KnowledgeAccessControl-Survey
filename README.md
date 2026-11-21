<div align="center">

<img src="./assets/logo-llama-access-control.png" width="120" alt="KAC mascot: a bespectacled llama wearing an ACCESS CONTROL badge and working at a laptop">

# Knowledge Access Control for Large Language Models: A Survey

**Who is allowed to make the model say what?**

A taxonomy, an end-to-end control framework, and an evaluation baseline for permission-aware LLM knowledge access.

[![Paper (EN)](https://img.shields.io/badge/Paper-English%20PDF-b31b1b.svg)](./Survey_Paper_en_acmart.pdf)
[![Paper (中文)](https://img.shields.io/badge/Paper-%E4%B8%AD%E6%96%87%E7%89%88-b31b1b.svg)](./Survey_Paper.pdf)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![arXiv](https://img.shields.io/badge/arXiv-XXXX.XXXXX-b31b1b.svg)](#citation)

<sub>中文导读见 <a href="./README.zh-CN.md">README.zh-CN.md</a></sub>

</div>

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
| 5 | **Permission-aware output control** | Generation and delivery | In-generation intervention; post-generation review | DExperts, Neurologic decoding, CARE, KELP, ARBITER, Llama Guard |
| 6 | **Retrieval-pipeline control** | The external knowledge pipeline | Index and retrieval control; context construction; derived disclosure control | SecureRAG, PrivRAG, GAC, HoneyBee, Private-RAG, ContextGuard-RAG, OCELOT |

Fourteen subcategories are described in detail — with mechanism, representative work, and failure modes — in **[docs/taxonomy.md](./docs/taxonomy.md)** (paper §4).

<div align="center">
  <img src="./assets/fig1-background.png" width="92%" alt="Why conventional access control does not transfer to LLMs">
  <br>
  <sub><b>Figure.</b> Why object-boundary access control does not transfer to LLMs, and what replaces it (paper §1, §3).</sub>
</div>

## Paper list by route

<!-- PAPER-LIST:START -->
Every study the survey cites in §4, in citation order: **110 citations** resolving to **101 unique papers**, grouped into the six routes and fourteen subcategories. Per-subcategory mechanism summaries live in [docs/technical-routes.md](./docs/technical-routes.md) (中文版: [docs/technical-routes.zh-CN.md](./docs/technical-routes.zh-CN.md)).

<div align="center">
  <img src="./assets/fig4-taxonomy.png" width="100%" alt="Bilingual taxonomy of LLM knowledge access control">
  <br>
  <sub><b>Figure.</b> The fourteen subcategories, their mechanism families, and representative work (paper Figure 4).</sub>
</div>

| Route | Subcategories | Papers |
|---|---|---:|
| [1. Parameter and Representation Control](#1-parameter-and-representation-control) | Parameter control · Representation intervention | 28 |
| [2. Prompt-Based Control](#2-prompt-based-control) | Permission context injection · Instruction structuring | 15 |
| [3. Authorization Decisions](#3-authorization-decisions) | Discriminative decisions · Generative reasoning · Policy-enhanced verification | 11 |
| [4. Permission-Conditioned Fine-Tuning](#4-permission-conditioned-fine-tuning) | Explicit authorization conditions · Implicit authorization signals | 16 |
| [5. Permission-Aware Output Control](#5-permission-aware-output-control) | In-generation intervention · Post-generation review | 21 |
| [6. Retrieval-Pipeline Control](#6-retrieval-pipeline-control) | Index and retrieval control · Context construction · Derived disclosure control | 19 |
| | **Total** | **110** |

A paper cited along several routes appears under each of them; entries are generated from `reference.bib`.

### 1. Parameter and Representation Control

*Paper §4.1 · 28 citations*

#### 1.1 Parameter Control · 17 papers

Authorization decisions are mapped onto model components or computation paths: which module loads, which experts route, whether a locked parameter set decrypts. Three implementation patterns appear in the literature: module composition, expert routing, and weight locking.

- **[Parameter-efficient transfer learning for NLP](https://proceedings.mlr.press/v97/houlsby19a.html)** — Houlsby et al., *ICML*, 2019.
- **[LoRA: Low-rank adaptation of large language models](https://openreview.net/forum?id=nZeVKeeFYf9)** — Hu et al., *ICLR*, 2022.
- **[Permissioned LLMs: Enforcing access control in large language models](https://arxiv.org/abs/2505.22860)** — Jayaraman et al., *NeurIPS*, 2025.
- **[AdapterSwap: Continuous training of LLMs with data removal and access-control guarantees](https://ceur-ws.org/Vol-3920/paper12.pdf)** — Fleshman and Van Durme, *CAMLIS*, 2024.
- **[AC-LoRA: (Almost) training-free access control aware multi-modal LLMs](https://doi.org/10.52202/085713-1827)** — Lazier et al., *NeurIPS*, 2025.
- **[Modular pretraining enables access control](https://proceedings.mlr.press/v306/roland26a.html)** — Roland et al., *ICML*, 2026.
- **[Information Flow Control in Machine Learning through Modular Model Architecture](https://www.usenix.org/conference/usenixsecurity24/presentation/tiwari)** — Tiwari et al., *USENIX Security*, 2024.
- **[Training plug-and-play knowledge modules with deep context distillation](https://openreview.net/forum?id=ghyyHZYORi)** — Caccia et al., *COLM*, 2025.
- **[No more, no less: Least-privilege language models](https://proceedings.mlr.press/v306/rauba26a.html)** — Rauba et al., *ICML*, 2026.
- **[SecureLLM: Using Inference-time Compositionality to Build Secure Language Models](https://aclanthology.org/2026.privatenlp-main.3/)** — Alabdulkareem et al., *PrivateNLP Workshop*, 2026.
- **[DOMBA: Double model balancing for access-controlled language models via minimum-bounded aggregation](https://doi.org/10.1609/aaai.v39i23.34695)** — Segal et al., *AAAI*, 2025.
- **[Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity](https://jmlr.org/papers/v23/21-0998.html)** — Fedus et al., *JMLR*, 2022.
- **[FlexOLMo: Open language models for flexible data use](https://doi.org/10.52202/085713-5530)** — Shi et al., *NeurIPS*, 2025.
- **[Policy-Masked Private Experts: Auditable and Reversible Capability Access Control in Sparse MoE Models](https://arxiv.org/abs/2608.06690)** — Huang and Singh, *arXiv preprint*, 2026.
- **[Probabilistic selective encryption of convolutional neural networks for hierarchical services](https://openaccess.thecvf.com/content/CVPR2021/html/Tian_Probabilistic_Selective_Encryption_of_Convolutional_Neural_Networks_for_Hierarchical_Services_CVPR_2021_paper.html)** — Tian et al., *CVPR*, 2021.
- **[SECNEURON: Reliable and flexible abuse control in local LLMs via hybrid neuron encryption](https://arxiv.org/abs/2506.05242)** — Wang et al., *arXiv preprint*, 2025.
- **[Toward open weight models without risks: Separating public and private capabilities in LLMs](https://arxiv.org/abs/2606.21638)** — El Feghali et al., *arXiv preprint*, 2026.

<div align="center">
  <img src="./assets/fig5-parameter-control.png" width="92%" alt="Schematic of parameter control methods">
  <br>
  <sub><b>Figure 5.</b> Schematic of parameter control methods.</sub>
</div>

#### 1.2 Representation Intervention · 11 papers

Authorization states constrain inference-time hidden representations through shifts, projections, gates, or reference-state guidance, limiting the activation and disclosure of unauthorized knowledge.

- **[Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](https://proceedings.mlr.press/v80/kim18d.html)** — Kim et al., *ICML*, 2018.
- **[Representation engineering: A top-down approach to AI transparency](https://arxiv.org/abs/2310.01405)** — Zou et al., *arXiv preprint*, 2023.
- **[LEACE: Perfect linear concept erasure in closed form](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d066d21c619d0a78c5b557fa3291a8f4-Abstract-Conference.html)** — Belrose et al., *NeurIPS*, 2023.
- **[Permit: Permission-Aware Representation Intervention for Controlled Generation in Large Language Models](https://arxiv.org/abs/2605.09480)** — Sun et al., *arXiv preprint*, 2026.
- **[Prototypical networks for few-shot learning](https://proceedings.neurips.cc/paper_files/paper/2017/hash/cb8da6767461f2812ae4290eac7cbc42-Abstract.html)** — Snell et al., *NeurIPS*, 2017.
- **[Steering Llama 2 via contrastive activation addition](https://doi.org/10.18653/v1/2024.acl-long.828)** — Rimsky et al., *ACL*, 2024.
- **[Activation-space anchored access control for multi-class permission reasoning in large language models](https://arxiv.org/abs/2601.13630)** — Zhang et al., *arXiv preprint*, 2026.
- **[Inference-time intervention: Eliciting truthful answers from a language model](https://proceedings.neurips.cc/paper_files/paper/2023/hash/81b8390039b7302c909cb769f8b6cd93-Abstract-Conference.html)** — Li et al., *NeurIPS*, 2023.
- **[MEUV: Achieving fine-grained capability activation in large language models via mutually exclusive unlock vectors](https://arxiv.org/abs/2509.12221)** — Tong et al., *arXiv preprint*, 2025.
- **[Towards inference-time category-wise safety steering for large language models](https://mlanthology.org/neuripsw/2024/bhattacharjee2024neuripsw-inferencetime/)** — Bhattacharjee et al., *NeurIPS 2024 Workshops: SafeGenAI*, 2024.
- **[Identifying and manipulating personality traits in LLMs through activation engineering](https://arxiv.org/abs/2412.10427)** — Allbert et al., *arXiv preprint*, 2024.

<div align="center">
  <img src="./assets/fig6-representation-intervention.png" width="92%" alt="Schematic of representation intervention methods">
  <br>
  <sub><b>Figure 6.</b> Schematic of representation intervention methods.</sub>
</div>

### 2. Prompt-Based Control

*Paper §4.2 · 15 citations*

#### 2.1 Permission Context Injection · 7 papers

Authentication and authorization results are expressed in the prompt itself: roles, permission levels, resource domains and sensitivity, disclosure granularity, purpose, and refusal conditions.

- **[Role-aware language models for secure and contextualized access control in organizations](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)** — Almheiri et al., *IJCNLP-AACL*, 2025.
- **[Permissioned LLMs: Enforcing access control in large language models](https://arxiv.org/abs/2505.22860)** — Jayaraman et al., *NeurIPS*, 2025.
- **[Role-conditioned refusals: Evaluating access control reasoning in large language models](https://doi.org/10.18653/v1/2026.findings-eacl.316)** — Klisura et al., *Findings of EACL 2026*, 2026.
- **[Context-aware secure prompt engineering for large language models using ERP metadata and role-based data constraints](https://doi.org/10.1109/COMSNETS67989.2026.11418265)** — Gupta and Sahoo, *COMSNETS*, 2026.
- **[Chain-of-authorization: Embedding authorization into large language models](https://arxiv.org/abs/2603.22869)** — Li et al., *arXiv preprint*, 2026.
- **[NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails](https://aclanthology.org/2023.emnlp-demo.40/)** — Rebedea et al., *EMNLP*, 2023.
- **[Encrypted Prompt: Securing LLM Applications Against Unauthorized Actions](https://arxiv.org/abs/2503.23250)** — Chan, *arXiv preprint*, 2025.

#### 2.2 Instruction Structuring · 8 papers

Trusted control information is separated from untrusted input, so instruction override, permission spoofing, and access-control bypass become harder to mount.

- **[The essence of command injection attacks in web applications](https://doi.org/10.1145/1111037.1111070)** — Su and Wassermann, *POPL*, 2006.
- **[On automated prepared statement generation to remove SQL injection vulnerabilities](https://doi.org/10.1016/j.infsof.2008.08.002)** — Thomas et al., *Information and Software Technology*, 2009.
- **[StruQ: Defending against prompt injection with structured queries](https://www.usenix.org/conference/usenixsecurity25/presentation/chen-sizhe)** — Chen et al., *USENIX Security*, 2025.
- **[Defending against indirect prompt injection attacks with spotlighting](https://arxiv.org/abs/2403.14720)** — Hines et al., *arXiv preprint*, 2024.
- **[Keying hash functions for message authentication](https://doi.org/10.1007/3-540-68697-5_1)** — Bellare et al., *CRYPTO*, 1996.
- **[FATH: Authentication-based test-time defense against indirect prompt injection attacks](https://arxiv.org/abs/2410.21492)** — Wang et al., *arXiv preprint*, 2024.
- **[Prompt fencing: A cryptographic approach to establishing security boundaries in large language model prompts](https://arxiv.org/abs/2511.19727)** — Peh, *arXiv preprint*, 2025.
- **To protect the LLM agent against the prompt injection attack with polymorphic prompt** — Wang et al., *DSN-S*, 2025.

<div align="center">
  <img src="./assets/fig7-prompt-engineering.png" width="92%" alt="Schematic of prompt-based control methods (spans 2.1 and 2.2)">
  <br>
  <sub><b>Figure 7.</b> Schematic of prompt-based control methods (spans 2.1 and 2.2).</sub>
</div>

### 3. Authorization Decisions

*Paper §4.3 · 11 citations*

#### 3.1 Discriminative Decisions · 3 papers

Permissions, requests, object attributes, policies, and context are mapped to labels such as permit, partial permit, and deny, which supports threshold calibration and offline evaluation.

- **[Role-aware language models for secure and contextualized access control in organizations](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)** — Almheiri et al., *IJCNLP-AACL*, 2025.
- **[OrgAccess: A benchmark for role based access control in organization scale LLMs](https://arxiv.org/abs/2505.19165)** — Sanyal et al., *arXiv preprint*, 2025.
- **[Embarrassingly simple access control for large language models](https://openreview.net/pdf?id=Re0fXzBeXH)** — Rammouz et al., *IJCNLP-AACL*, 2026.

#### 3.2 Generative Reasoning · 4 papers

The model produces decision rationales, permission recommendations, or candidate operations that are then verified or enforced downstream.

- **[Can LLMs make (personalized) access control decisions?](https://arxiv.org/abs/2511.20284)** — Groschupp et al., *arXiv preprint*, 2025.
- **[Role-conditioned refusals: Evaluating access control reasoning in large language models](https://doi.org/10.18653/v1/2026.findings-eacl.316)** — Klisura et al., *Findings of EACL 2026*, 2026.
- **[A Database-Independent LLM Framework for Real-Time Authorization in Retrieval-Augmented Generation](https://openreview.net/pdf?id=gdgGCQJd9X)** — Yesil et al., *AAAI 2026 Workshop on Trustworthy Agentic AI*, 2026.
- **[Policy-aware generative AI for safe, auditable data access governance](https://arxiv.org/abs/2510.23474)** — Al Mandalawi et al., *KSE*, 2025.

#### 3.3 Policy-Enhanced Verification · 4 papers

Authorization is strengthened by external policy evidence or independent checks rather than by the generator's own judgement.

- **[PolicyBank: Evolving policy understanding for evolving agents](https://openreview.net/forum?id=UpebmBXKhP)** — Choi et al., *ICLR Lifelong Agent Workshop*, 2026.
- **[Role-conditioned refusals: Evaluating access control reasoning in large language models](https://doi.org/10.18653/v1/2026.findings-eacl.316)** — Klisura et al., *Findings of EACL 2026*, 2026.
- **[DePLOI: Applying NL2SQL to synthesize and audit database access control](https://arxiv.org/abs/2402.07332)** — Subramaniam and Krishnan, *arXiv preprint*, 2024.
- **[BDI Agent-Based Access Control Reasoning for Multimodal Retrieval-Augmented Generation](https://doi.org/10.32473/flairs.39.1.141759)** — Yesil et al., *FLAIRS*, 2026.

<div align="center">
  <img src="./assets/fig8-authorization-decision.png" width="92%" alt="Schematic of authorization decision methods (spans 3.1 to 3.3)">
  <br>
  <sub><b>Figure 8.</b> Schematic of authorization decision methods (spans 3.1 to 3.3).</sub>
</div>

### 4. Permission-Conditioned Fine-Tuning

*Paper §4.4 · 16 citations*

#### 4.1 Explicit Authorization Conditions · 9 papers

Roles, resource permissions, and rules enter supervised fine-tuning, preference optimization, or parameter-efficient training, so the model learns permission-dependent responses and authorization reasoning.

- **[Role-aware language models for secure and contextualized access control in organizations](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)** — Almheiri et al., *IJCNLP-AACL*, 2025.
- **[Towards sensitivity-aware language models](https://proceedings.mlr.press/v300/fazlija26a.html)** — Fazlija et al., *AISTATS*, 2026.
- **[Role-conditioned refusals: Evaluating access control reasoning in large language models](https://doi.org/10.18653/v1/2026.findings-eacl.316)** — Klisura et al., *Findings of EACL 2026*, 2026.
- **[Contextual Candour: Role-Aware Graduated Disclosure for LLMs over Mixed-Sensitivity Contexts](https://arxiv.org/abs/2610.28067)** — Srivastav et al., *arXiv preprint*, 2026.
- **[Chain-of-authorization: Embedding authorization into large language models](https://arxiv.org/abs/2603.22869)** — Li et al., *arXiv preprint*, 2026.
- **[Task-driven fine-grained authorization via explainable LLM reasoning](https://doi.org/10.1007/978-981-95-4088-4_38)** — Li et al., *ICONIP*, 2026.
- **LLMAC: A global and explainable access control framework with large language model** — Zisad and Hasan, *CCNC*, 2026.
- **[RNR: Teaching large language models to follow roles and rules](https://mlanthology.org/icmlw/2024/wang2024icmlw-rnr/)** — Wang et al., *ICML 2024 Workshops: FM-Wild*, 2024.
- **[SteerLM: Attribute conditioned SFT as an (user-steerable) alternative to RLHF](https://doi.org/10.18653/v1/2023.findings-emnlp.754)** — Dong et al., *Findings of EMNLP 2023*, 2023.

#### 4.2 Implicit Authorization Signals · 7 papers

Permission conditions stay implicit - random keys, identity cues, or special tokens - so the model learns a signal-to-privilege mapping and only requests carrying the signal unlock restricted knowledge.

- **[SudoLM: Learning access control of parametric knowledge with authorization alignment](https://doi.org/10.18653/v1/2025.acl-long.1318)** — Liu et al., *ACL*, 2025.
- **[sudoLLM: On multi-role alignment of language models](https://doi.org/10.18653/v1/2025.findings-emnlp.21)** — Saha et al., *Findings of EMNLP 2025*, 2025.
- **[Stress-testing capability elicitation with password-locked models](https://doi.org/10.52202/079017-2209)** — Greenblatt et al., *NeurIPS*, 2024.
- **[Locket: Robust feature-locking technique for language models](https://doi.org/10.18653/v1/2026.acl-long.626)** — He et al., *ACL*, 2026.
- **[Instructional fingerprinting of large language models](https://doi.org/10.18653/v1/2024.naacl-long.180)** — Xu et al., *NAACL*, 2024.
- **[BackdoorAlign: Mitigating Fine-tuning based Jailbreak Attack with Backdoor Enhanced Safety Alignment](https://doi.org/10.52202/079017-0169)** — Wang et al., *NeurIPS*, 2024.
- **[Backdoor4Good: Benchmarking beneficial uses of backdoors in LLMs](https://arxiv.org/abs/2603.07452)** — Li et al., *arXiv preprint*, 2026.

<div align="center">
  <img src="./assets/fig9-permission-tuning.png" width="92%" alt="Schematic of permission-conditioned fine-tuning (spans 4.1 and 4.2)">
  <br>
  <sub><b>Figure 9.</b> Schematic of permission-conditioned fine-tuning (spans 4.1 and 4.2).</sub>
</div>

### 5. Permission-Aware Output Control

*Paper §4.5 · 21 citations*

#### 5.1 In-generation Intervention · 11 papers

Enforcement moves into response formation, constraining candidate tokens, internal representations, or generation trajectories.

- **[DExperts: Decoding-time controlled text generation with experts and anti-experts](https://doi.org/10.18653/v1/2021.acl-long.522)** — Liu et al., *ACL*, 2021.
- **[NeuroLogic A*esque decoding: Constrained text generation with lookahead heuristics](https://doi.org/10.18653/v1/2022.naacl-main.57)** — Lu et al., *NAACL*, 2022.
- **[CBF-LLM: Safe control for LLM alignment](https://arxiv.org/abs/2408.15625)** — Miyaoka and Inoue, *arXiv preprint*, 2024.
- **[Anchored decoding: Provably reducing copyright risk for any language model](https://proceedings.mlr.press/v306/he26k.html)** — He et al., *ICML*, 2026.
- **[LiSeCo: Linear semantic control for language generation](https://openreview.net/forum?id=a3o2pzZuvE)** — Cheng and Amo Alonso, *TMLR*, 2026.
- **[SCAR: Sparse conditioned autoencoders for concept detection and steering in LLMs](https://neurips.cc/virtual/2024/103293)** — Härle et al., *NeurIPS SoLaR Workshop*, 2024.
- **[DTPA: Dynamic token-level prefix augmentation for controllable text generation](https://arxiv.org/abs/2508.04047)** — Yang et al., *arXiv preprint*, 2025.
- **[CARE: Decoding-time safety alignment via rollback and introspection intervention](https://doi.org/10.52202/085713-1706)** — Hu et al., *NeurIPS*, 2025.
- **[PlugGuard: A streaming safeguard for large models via Latent dynamics-guided risk detection](https://arxiv.org/abs/2510.09694)** — Li et al., *arXiv preprint*, 2025.
- **[COLD decoding: Energy-based constrained text generation with Langevin dynamics](https://doi.org/10.52202/068431-0693)** — Qin et al., *NeurIPS*, 2022.
- **[DLM-SWAI: Steering diffusion language models before they unmask](https://arxiv.org/abs/2605.29626)** — An and Han, *arXiv preprint*, 2026.

#### 5.2 Post-generation Review · 10 papers

Unauthorized content is identified before delivery using trusted identity, protected-object attributes, and policies, then blocked, redacted, reduced, or rewritten.

- **[Towards a HIPAA compliant agentic AI system in healthcare](https://arxiv.org/abs/2504.17669)** — Neupane et al., *arXiv preprint*, 2025.
- **[Deploying privacy guardrails for LLMs: A comparative analysis of real-world applications](https://arxiv.org/abs/2501.12456)** — Asthana et al., *arXiv preprint*, 2025.
- **[RedactionBench](https://arxiv.org/abs/2606.18782)** — Brynjólfsson et al., *arXiv preprint*, 2026.
- **[ARBITER: AI-driven filtering for role-based access control](https://arxiv.org/abs/2512.20535)** — Lorenzo et al., *arXiv preprint*, 2025.
- **[Llama Guard: LLM-based input-output safeguard for human-AI conversations](https://arxiv.org/abs/2312.06674)** — Inan et al., *arXiv preprint*, 2023.
- **[AEGIS2.0: A diverse AI safety dataset and risks taxonomy for alignment of LLM guardrails](https://doi.org/10.18653/v1/2025.naacl-long.306)** — Ghosh et al., *NAACL*, 2025.
- **[FlexGuard: Continuous risk scoring for strictness-adaptive LLM content moderation](https://doi.org/10.18653/v1/2026.acl-long.263)** — Ding et al., *ACL*, 2026.
- **[SafeGPT: Preventing data leakage and unethical outputs in enterprise LLM use](https://arxiv.org/abs/2601.06366)** — Desai et al., *arXiv preprint*, 2026.
- **[NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails](https://aclanthology.org/2023.emnlp-demo.40/)** — Rebedea et al., *EMNLP*, 2023.
- **[Truthful text sanitization guided by inference attacks](https://doi.org/10.1016/j.asoc.2025.114013)** — Pilán et al., *Applied Soft Computing*, 2025.

<div align="center">
  <img src="./assets/fig10-output-control.png" width="92%" alt="Schematic of permission-aware output control (spans 5.1 and 5.2)">
  <br>
  <sub><b>Figure 10.</b> Schematic of permission-aware output control (spans 5.1 and 5.2).</sub>
</div>

### 6. Retrieval-Pipeline Control

*Paper §4.6 · 19 citations*

#### 6.1 Index and Retrieval Control · 11 papers

Documents, passages, or fields are filtered by subject and resource permissions before they enter the model context.

- **Integrating access control with retrieval-augmented generation: A proof of concept for managing sensitive patient profiles** — Chen et al., *SAC*, 2025.
- **[Metadata-aware RAG for Enforcing Access Control and Metadata-based Filtering: Proof of Concept and Evaluation](https://doi.org/10.1145/3769002.3769952)** — Chen and Taipalus, *RACS*, 2026.
- **[Policy-based access control in federated clinical question answering](https://hdl.handle.net/1721.1/156813)** — Chen, *arXiv preprint*, 2024.
- **[Permission-Aware RAG: Identity and Access Management (IAM)-Based Access Filtering in Multi-Resource Environments](https://doi.org/10.1109/ACCESS.2025.3628960)** — Jeong and Lee, *IEEE Access*, 2025.
- **[Authorization-First Retrieval: Enforcing Least Privilege in Multi-Agent RAG Systems](https://aclanthology.org/2026.trustnlp-main.15/)** — Namboothiri, *TrustNLP*, 2026.
- **[Securing the Agent: Vendor-Neutral, Multitenant Enterprise Retrieval and Tool Use](https://arxiv.org/abs/2605.05287)** — Arceo and Narsing, *CAIS*, 2026.
- **[Governed LLM Interfaces for Enterprise Data Access: Chat-Based Querying with Policy Constraints](https://lajispr.org/index.php/publication/article/view/92)** — Katangoori et al., *arXiv preprint*, 2025.
- **[Key-Parametrized Embeddings for Access Control in Retrieval-Augmented Generation](https://doi.org/10.1109/COMPSAC69091.2026.00386)** — Thuillier et al., *COMPSAC*, 2026.
- **[HONEYBEE: Efficient Role-Based Access Control for Vector Databases via Dynamic Partitioning](https://doi.org/10.1145/3786625)** — Zhong et al., *PACMMOD*, 2026.
- **[SecureRAG: End-to-End Secure Retrieval-Augmented Generation](https://hal.cse.msu.edu/papers/securerag-end-to-end-secure-rag/)** — Bassit and Boddeti, *NeurIPS GenAI4Health Workshop*, 2025.
- **[PrivRAG: A Privacy-Preserving Retrieval-Augmented Generation Protocol for LLM-Driven Voice Assistants](https://doi.org/10.1109/Trustcom66490.2025.00122)** — Chang et al., *TrustCom*, 2025.

#### 6.2 Context Construction · 4 papers

After resource authorization, passages, fields, and representations are restricted to the authorized granularity and to minimum necessary disclosure.

- **[Private-RAG: A Privacy-Preserving Retrieval-Augmented Generation Method for Large Model Inference](https://doi.org/10.3390/electronics15122567)** — Yang et al., *Electronics*, 2026.
- **[ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering](https://doi.org/10.3390/sym18091572)** — Alhwikem et al., *Symmetry*, 2026.
- **[Enhancing Power Enterprise Inspection and Supervision: A LoRA-Based Lightweight LLM Framework Integrating Retrieval-Augmented Generation and Prompt Engineering](https://doi.org/10.32604/cmc.2026.082804)** — Liu et al., *Computers, Materials & Continua*, 2026.
- **[SD-RAG: A Framework for Secure Selective Disclosure in Retrieval-Augmented Generation against Single-Turn Prompt-Leaking Attacks](https://doi.org/10.1016/j.eswa.2026.133154)** — Al Masoud et al., *Expert Systems with Applications*, 2026.

#### 6.3 Derived Disclosure Control · 4 papers

Checks whether what is disclosed after retrieval, combination, cross-component propagation, and generation still respects subject permissions and transmission constraints.

- **[Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents](https://doi.org/10.1109/ACCESS.2026.3730363)** — Sangaraju and Vissa, *IEEE Access*, 2026.
- **[ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering](https://doi.org/10.3390/sym18091572)** — Alhwikem et al., *Symmetry*, 2026.
- **[OCELOT: Inference-Leakage Budgets for Privacy-Preserving LLM Agents](https://arxiv.org/abs/2606.12341)** — Xie and Li, *arXiv preprint*, 2026.
- **[CI-RELAY: Contextual Integrity Mediation for Privacy in LLM-based Multi-Agent Systems](https://doi.org/10.18653/2026.findings-emnlp.2421)** — Hu et al., *Findings of EMNLP 2026*, 2026.

<div align="center">
  <img src="./assets/fig11-rag-control.png" width="92%" alt="Schematic of retrieval-pipeline control (spans 6.1 to 6.3)">
  <br>
  <sub><b>Figure 11.</b> Schematic of retrieval-pipeline control (spans 6.1 to 6.3).</sub>
</div>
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
| New to the problem | [Figure 1](./assets/fig1-background.png) and [Figure 2](./assets/fig2-concept-boundary.png) | §1–§2 of the [paper](./Survey_Paper_en_acmart.pdf) |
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
├── Survey_Paper_en_acmart.pdf
├── Survey_Paper.pdf
├── CITATION.cff
├── CONTRIBUTING.md
└── LICENSE
```

## Citation

If this survey or its taxonomy helps your work, please cite it:

```bibtex
@article{kacsurvey2026,
  title   = {Knowledge Access Control for Large Language Models: A Survey},
  author  = {<Author list>},
  journal = {Manuscript},
  year    = {2026}
}
```

A machine-readable record lives in [CITATION.cff](./CITATION.cff). The arXiv identifier will replace `XXXX.XXXXX` once the preprint is announced.

## Contributing

Corrections, missing work, and taxonomy suggestions are welcome — please read [CONTRIBUTING.md](./CONTRIBUTING.md) first, then open an issue or a pull request. Papers are listed only when they contribute a mechanism that maps to one of the fourteen subcategories.

## License

Text and figures are released under [CC BY 4.0](./LICENSE). If you reuse a figure, please attribute this survey.
