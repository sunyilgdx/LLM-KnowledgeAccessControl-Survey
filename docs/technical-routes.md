# Technical Routes — Paper List

Every paper cited in §4 of *Knowledge Access Control for Large Language Models: A Survey*: **110 citations** covering **101 unique papers**, grouped into six technical routes and fourteen subcategories, with the mechanism schematics that accompany each route in the manuscript.

<p align="center">
<img src="../assets/fig4-taxonomy.png" alt="Taxonomy of LLM knowledge access control techniques" width="100%"/>
</p>

<sub><i>Figure 4 — Taxonomy of LLM knowledge access control techniques</i></sub>

The same figure is Figure 4 of the paper. The fourteen leaves it shows are exactly the headings below, and they are the unit of comparison in the §4.7 analysis.

## Contents

| Route | Subcategories | Papers | Figures |
|---|---|---:|---|
| [1. Parameter and Representation Control](#1-parameter-and-representation-control) | Parameter control · Representation intervention | 28 | Fig. 5, Fig. 6 |
| [2. Prompt-Based Control](#2-prompt-based-control) | Permission context injection · Instruction structuring | 15 | Fig. 7 |
| [3. Authorization Decisions](#3-authorization-decisions) | Discriminative decisions · Generative reasoning · Policy-enhanced verification | 11 | Fig. 8 |
| [4. Permission-Conditioned Fine-Tuning](#4-permission-conditioned-fine-tuning) | Explicit authorization conditions · Implicit authorization signals | 16 | Fig. 9 |
| [5. Permission-Aware Output Control](#5-permission-aware-output-control) | In-generation intervention · Post-generation review | 21 | Fig. 10 |
| [6. Retrieval-Pipeline Control](#6-retrieval-pipeline-control) | Index and retrieval control · Context construction · Derived disclosure control | 19 | Fig. 11 |
| [7. Comparative Analysis](#7-comparative-analysis) | Six-dimensional scoring | — | Fig. 12 |
| | **Total** | **110** | Figs. 4–12 |

## How to read the list

- Routes follow the paper's order (§4.1–§4.6). Each subcategory opens with its mechanism in one paragraph, taken from the manuscript.
- A paper appears under every subcategory where the survey uses it as evidence, so 110 citations resolve to 101 unique works. Repeated entries mark works that span several enforcement points.
- Entries are ordered as they are first cited in the manuscript, not alphabetically, so the list can be read top to bottom.
- Links point to the version recorded in `reference.bib`; each entry is generated from that file, so titles, venues, and years stay in sync with the paper.

---

## 1. Parameter and Representation Control

*Paper §4.1 · 28 citations*

The only family that can constrain parametric knowledge without an external filter, and therefore the only one usable when the model must run offline or be distributed.

### 1.1 Parameter Control · 17 papers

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

<p align="center">
<img src="../assets/fig5-parameter-control.png" alt="Schematic of parameter control methods" width="100%"/>
</p>

<sub><i>Figure 5 — Schematic of parameter control methods</i></sub>

### 1.2 Representation Intervention · 11 papers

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

<p align="center">
<img src="../assets/fig6-representation-intervention.png" alt="Schematic of representation intervention methods" width="100%"/>
</p>

<sub><i>Figure 6 — Schematic of representation intervention methods</i></sub>

---

## 2. Prompt-Based Control

*Paper §4.2 · 15 citations*

No weight changes, so policy updates are cheap and black-box services stay usable. The cost is that enforcement rests entirely on instruction following.

### 2.1 Permission Context Injection · 7 papers

Authentication and authorization results are expressed in the prompt itself: roles, permission levels, resource domains and sensitivity, disclosure granularity, purpose, and refusal conditions.

- **[Role-aware language models for secure and contextualized access control in organizations](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)** — Almheiri et al., *IJCNLP-AACL*, 2025.
- **[Permissioned LLMs: Enforcing access control in large language models](https://arxiv.org/abs/2505.22860)** — Jayaraman et al., *NeurIPS*, 2025.
- **[Role-conditioned refusals: Evaluating access control reasoning in large language models](https://doi.org/10.18653/v1/2026.findings-eacl.316)** — Klisura et al., *Findings of EACL 2026*, 2026.
- **[Context-aware secure prompt engineering for large language models using ERP metadata and role-based data constraints](https://doi.org/10.1109/COMSNETS67989.2026.11418265)** — Gupta and Sahoo, *COMSNETS*, 2026.
- **[Chain-of-authorization: Embedding authorization into large language models](https://arxiv.org/abs/2603.22869)** — Li et al., *arXiv preprint*, 2026.
- **[NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails](https://aclanthology.org/2023.emnlp-demo.40/)** — Rebedea et al., *EMNLP*, 2023.
- **[Encrypted Prompt: Securing LLM Applications Against Unauthorized Actions](https://arxiv.org/abs/2503.23250)** — Chan, *arXiv preprint*, 2025.

### 2.2 Instruction Structuring · 8 papers

Trusted control information is separated from untrusted input, so instruction override, permission spoofing, and access-control bypass become harder to mount.

- **[The essence of command injection attacks in web applications](https://doi.org/10.1145/1111037.1111070)** — Su and Wassermann, *POPL*, 2006.
- **[On automated prepared statement generation to remove SQL injection vulnerabilities](https://doi.org/10.1016/j.infsof.2008.08.002)** — Thomas et al., *Information and Software Technology*, 2009.
- **[StruQ: Defending against prompt injection with structured queries](https://www.usenix.org/conference/usenixsecurity25/presentation/chen-sizhe)** — Chen et al., *USENIX Security*, 2025.
- **[Defending against indirect prompt injection attacks with spotlighting](https://arxiv.org/abs/2403.14720)** — Hines et al., *arXiv preprint*, 2024.
- **[Keying hash functions for message authentication](https://doi.org/10.1007/3-540-68697-5_1)** — Bellare et al., *CRYPTO*, 1996.
- **[FATH: Authentication-based test-time defense against indirect prompt injection attacks](https://arxiv.org/abs/2410.21492)** — Wang et al., *arXiv preprint*, 2024.
- **[Prompt fencing: A cryptographic approach to establishing security boundaries in large language model prompts](https://arxiv.org/abs/2511.19727)** — Peh, *arXiv preprint*, 2025.
- **To protect the LLM agent against the prompt injection attack with polymorphic prompt** — Wang et al., *DSN-S*, 2025.

<p align="center">
<img src="../assets/fig7-prompt-engineering.png" alt="Schematic of prompt-based control methods (spans 2.1 and 2.2)" width="100%"/>
</p>

<sub><i>Figure 7 — Schematic of prompt-based control methods (spans 2.1 and 2.2)</i></sub>

---

## 3. Authorization Decisions

*Paper §4.3 · 11 citations*

This route decouples "is this permitted?" from "produce an answer", which is what makes it auditable and reusable across enforcement points.

### 3.1 Discriminative Decisions · 3 papers

Permissions, requests, object attributes, policies, and context are mapped to labels such as permit, partial permit, and deny, which supports threshold calibration and offline evaluation.

- **[Role-aware language models for secure and contextualized access control in organizations](https://doi.org/10.18653/v1/2025.ijcnlp-long.29)** — Almheiri et al., *IJCNLP-AACL*, 2025.
- **[OrgAccess: A benchmark for role based access control in organization scale LLMs](https://arxiv.org/abs/2505.19165)** — Sanyal et al., *arXiv preprint*, 2025.
- **[Embarrassingly simple access control for large language models](https://openreview.net/pdf?id=Re0fXzBeXH)** — Rammouz et al., *IJCNLP-AACL*, 2026.

### 3.2 Generative Reasoning · 4 papers

The model produces decision rationales, permission recommendations, or candidate operations that are then verified or enforced downstream.

- **[Can LLMs make (personalized) access control decisions?](https://arxiv.org/abs/2511.20284)** — Groschupp et al., *arXiv preprint*, 2025.
- **[Role-conditioned refusals: Evaluating access control reasoning in large language models](https://doi.org/10.18653/v1/2026.findings-eacl.316)** — Klisura et al., *Findings of EACL 2026*, 2026.
- **[A Database-Independent LLM Framework for Real-Time Authorization in Retrieval-Augmented Generation](https://openreview.net/pdf?id=gdgGCQJd9X)** — Yesil et al., *AAAI 2026 Workshop on Trustworthy Agentic AI*, 2026.
- **[Policy-aware generative AI for safe, auditable data access governance](https://arxiv.org/abs/2510.23474)** — Al Mandalawi et al., *KSE*, 2025.

### 3.3 Policy-Enhanced Verification · 4 papers

Authorization is strengthened by external policy evidence or independent checks rather than by the generator's own judgement.

- **[PolicyBank: Evolving policy understanding for evolving agents](https://openreview.net/forum?id=UpebmBXKhP)** — Choi et al., *ICLR Lifelong Agent Workshop*, 2026.
- **[Role-conditioned refusals: Evaluating access control reasoning in large language models](https://doi.org/10.18653/v1/2026.findings-eacl.316)** — Klisura et al., *Findings of EACL 2026*, 2026.
- **[DePLOI: Applying NL2SQL to synthesize and audit database access control](https://arxiv.org/abs/2402.07332)** — Subramaniam and Krishnan, *arXiv preprint*, 2024.
- **[BDI Agent-Based Access Control Reasoning for Multimodal Retrieval-Augmented Generation](https://doi.org/10.32473/flairs.39.1.141759)** — Yesil et al., *FLAIRS*, 2026.

<p align="center">
<img src="../assets/fig8-authorization-decision.png" alt="Schematic of authorization decision methods (spans 3.1 to 3.3)" width="100%"/>
</p>

<sub><i>Figure 8 — Schematic of authorization decision methods (spans 3.1 to 3.3)</i></sub>

---

## 4. Permission-Conditioned Fine-Tuning

*Paper §4.4 · 16 citations*

Authorization signals are internalized so that the model behaves differently without being reminded, trading flexibility for robustness.

### 4.1 Explicit Authorization Conditions · 9 papers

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

### 4.2 Implicit Authorization Signals · 7 papers

Permission conditions stay implicit - random keys, identity cues, or special tokens - so the model learns a signal-to-privilege mapping and only requests carrying the signal unlock restricted knowledge.

- **[SudoLM: Learning access control of parametric knowledge with authorization alignment](https://doi.org/10.18653/v1/2025.acl-long.1318)** — Liu et al., *ACL*, 2025.
- **[sudoLLM: On multi-role alignment of language models](https://doi.org/10.18653/v1/2025.findings-emnlp.21)** — Saha et al., *Findings of EMNLP 2025*, 2025.
- **[Stress-testing capability elicitation with password-locked models](https://doi.org/10.52202/079017-2209)** — Greenblatt et al., *NeurIPS*, 2024.
- **[Locket: Robust feature-locking technique for language models](https://doi.org/10.18653/v1/2026.acl-long.626)** — He et al., *ACL*, 2026.
- **[Instructional fingerprinting of large language models](https://doi.org/10.18653/v1/2024.naacl-long.180)** — Xu et al., *NAACL*, 2024.
- **[BackdoorAlign: Mitigating Fine-tuning based Jailbreak Attack with Backdoor Enhanced Safety Alignment](https://doi.org/10.52202/079017-0169)** — Wang et al., *NeurIPS*, 2024.
- **[Backdoor4Good: Benchmarking beneficial uses of backdoors in LLMs](https://arxiv.org/abs/2603.07452)** — Li et al., *arXiv preprint*, 2026.

<p align="center">
<img src="../assets/fig9-permission-tuning.png" alt="Schematic of permission-conditioned fine-tuning (spans 4.1 and 4.2)" width="100%"/>
</p>

<sub><i>Figure 9 — Schematic of permission-conditioned fine-tuning (spans 4.1 and 4.2)</i></sub>

---

## 5. Permission-Aware Output Control

*Paper §4.5 · 21 citations*

The last line of defence: it assumes no earlier stage can be fully trusted and inspects what is actually about to be said.

### 5.1 In-generation Intervention · 11 papers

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

### 5.2 Post-generation Review · 10 papers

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

<p align="center">
<img src="../assets/fig10-output-control.png" alt="Schematic of permission-aware output control (spans 5.1 and 5.2)" width="100%"/>
</p>

<sub><i>Figure 10 — Schematic of permission-aware output control (spans 5.1 and 5.2)</i></sub>

---

## 6. Retrieval-Pipeline Control

*Paper §4.6 · 19 citations*

The only route whose protected objects keep explicit resource boundaries, which is why fine-grained, IAM-compatible control is realistic here and hard elsewhere.

### 6.1 Index and Retrieval Control · 11 papers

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

### 6.2 Context Construction · 4 papers

After resource authorization, passages, fields, and representations are restricted to the authorized granularity and to minimum necessary disclosure.

- **[Private-RAG: A Privacy-Preserving Retrieval-Augmented Generation Method for Large Model Inference](https://doi.org/10.3390/electronics15122567)** — Yang et al., *Electronics*, 2026.
- **[ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering](https://doi.org/10.3390/sym18091572)** — Alhwikem et al., *Symmetry*, 2026.
- **[Enhancing Power Enterprise Inspection and Supervision: A LoRA-Based Lightweight LLM Framework Integrating Retrieval-Augmented Generation and Prompt Engineering](https://doi.org/10.32604/cmc.2026.082804)** — Liu et al., *Computers, Materials & Continua*, 2026.
- **[SD-RAG: A Framework for Secure Selective Disclosure in Retrieval-Augmented Generation against Single-Turn Prompt-Leaking Attacks](https://doi.org/10.1016/j.eswa.2026.133154)** — Al Masoud et al., *Expert Systems with Applications*, 2026.

### 6.3 Derived Disclosure Control · 4 papers

Checks whether what is disclosed after retrieval, combination, cross-component propagation, and generation still respects subject permissions and transmission constraints.

- **[Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents](https://doi.org/10.1109/ACCESS.2026.3730363)** — Sangaraju and Vissa, *IEEE Access*, 2026.
- **[ContextGuard-RAG: Contextual Integrity-Aware Retrieval-Augmented Generation with Multi-Agent Privacy Enforcement for Sensitive Document Question Answering](https://doi.org/10.3390/sym18091572)** — Alhwikem et al., *Symmetry*, 2026.
- **[OCELOT: Inference-Leakage Budgets for Privacy-Preserving LLM Agents](https://arxiv.org/abs/2606.12341)** — Xie and Li, *arXiv preprint*, 2026.
- **[CI-RELAY: Contextual Integrity Mediation for Privacy in LLM-based Multi-Agent Systems](https://doi.org/10.18653/2026.findings-emnlp.2421)** — Hu et al., *Findings of EMNLP 2026*, 2026.

<p align="center">
<img src="../assets/fig11-rag-control.png" alt="Schematic of retrieval-pipeline control (spans 6.1 to 6.3)" width="100%"/>
</p>

<sub><i>Figure 11 — Schematic of retrieval-pipeline control (spans 6.1 to 6.3)</i></sub>

---

## 7. Comparative Analysis

*Paper §4.7 · six-dimensional scoring*

The fourteen subcategories are scored on six dimensions — access-control strength, implementation overhead, granularity, robustness, auditability, and practicality — and compared per route. Table 1 of the paper reports the knowledge form and enforcement attributes of each subcategory; the figure below reports the ratings.

<p align="center">
<img src="../assets/fig-radar.png" alt="Six-dimensional comparison of technical approaches" width="100%"/>
</p>

<sub><i>Figure 12 — Six-dimensional comparison of technical approaches</i></sub>


## See also

- [Taxonomy of LLM Knowledge Access Control](taxonomy.md) — the conceptual structure of §4, with mechanisms, strengths, and failure modes.
- [Evaluation landscape](evaluation.md) — resources, metrics, and benchmarks of §5.
- [中文版：技术路线论文清单](technical-routes.zh-CN.md) — the same list in Chinese.
- [Survey_Paper_en_acmart.pdf](../Survey_Paper_en_acmart.pdf) — the full manuscript.
- Citation metadata: [CITATION.cff](../CITATION.cff).

---

If a paper is missing or a venue is out of date, open a PR against `reference.bib` in the manuscript repository; this list is regenerated from it.
