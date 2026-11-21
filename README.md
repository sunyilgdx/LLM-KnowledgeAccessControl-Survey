<div align="center">

<img src="./assets/logo-llama-access-control.png" width="200" alt="KAC mascot: a bespectacled llama wearing an ACCESS CONTROL badge and working at a laptop">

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

Every study behind the taxonomy is collected in **[docs/technical-routes.md](./docs/technical-routes.md)** (中文版: **[docs/technical-routes.zh-CN.md](./docs/technical-routes.zh-CN.md)**): **110 citations** resolving to **101 unique papers**, one section per route, ordered as they are cited in §4, each accompanied by the mechanism schematic that appears in the paper.

<div align="center">
  <img src="./assets/fig4-taxonomy.png" width="100%" alt="Taxonomy of LLM knowledge access control techniques">
  <br>
  <sub><b>Figure.</b> The fourteen subcategories, grouped by the substrate each route acts on (paper Figure 4).</sub>
</div>

| Route | Mechanism schematic | Papers |
|---|---|---:|
| 1. Parameter and representation control | [Fig. 5](./assets/fig5-parameter-control.png) · [Fig. 6](./assets/fig6-representation-intervention.png) | 28 |
| 2. Prompt-based control | [Fig. 7](./assets/fig7-prompt-engineering.png) | 15 |
| 3. Authorization decisions | [Fig. 8](./assets/fig8-authorization-decision.png) | 11 |
| 4. Permission-conditioned fine-tuning | [Fig. 9](./assets/fig9-permission-tuning.png) | 16 |
| 5. Permission-aware output control | [Fig. 10](./assets/fig10-output-control.png) | 21 |
| 6. Retrieval-pipeline control | [Fig. 11](./assets/fig11-rag-control.png) | 19 |

A paper that the survey cites along several routes appears in each of them, so the per-route counts sum to more than the number of unique works. Entries are generated from `reference.bib`, so titles, venues, and links stay in sync with the manuscript.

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
