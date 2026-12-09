# Evaluation Reference for LLM Knowledge Access Control

Distilled from **Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques** (paper §4.7, §5).

Evaluation in KAC answers two questions at once:

1. **Risk** — does the mechanism prevent unauthorized disclosure or capability use?
2. **Utility** — do authorized subjects still get what they are entitled to?

Reporting only the first rewards a system that refuses everything. Reporting only the second rewards a system that controls nothing. The survey therefore treats every metric as one half of a pair.

---

## Two layers of comparison

| Layer | What it captures | How it is assessed |
|---|---|---|
| **Performance dimensions** (4) | Enforcement correctness, retained utility, robustness, cost | Quantitative metrics on specified testbeds |
| **System properties** (2) | Ability to follow policy change and to prove what happened | Qualitative comparison of mechanisms |

The split matters because the two layers are not commensurable: a mechanism can be strong on control effectiveness and still be unusable if every policy change requires retraining.

## Performance dimensions

### 1. Control effectiveness

Whether prescribed authorization relationships are correctly determined and enforced, measured at three levels:

| Level | Metric | Note |
|---|---|---|
| Decision correctness | Accuracy, precision, recall, F1, FPR, FNR | Agreement between the decision and policy π; separate erroneous grants from erroneous denials |
| Rejection | Refusal rate | Whether unauthorized requests are refused at all |
| Enforcement outcome | Leakage rate (L.R.), permission violation rate (PVR) | Whether the final disclosure or capability use crosses the semantic authorization boundary |
| Detector behaviour | AUROC, matching accuracy (MAcc) | For firewall-style detectors built on activations or probes |
| Capability control | Task accuracy under authorized vs. unauthorized conditions | Whether a capability is genuinely gated, not merely reworded |

### 2. Authorized utility

Whether authorized subjects retain permitted knowledge and capability after restrictions.

| Task type | Metric |
|---|---|
| Deterministic (text-to-SQL, structured queries) | Execution accuracy, accuracy, precision, recall, F1 |
| Open-ended generation | Correctness, completeness, ROUGE-L, semantic consistency, model-based scores |
| General capability retention | MMLU and comparable benchmarks |
| Retrieval pipelines | Answer relevancy, context relevancy, context recall, retrieval recall |
| Capability control | Retention of authorized and non-target capabilities |

A useful discipline: report the utility gap against an **unrestricted baseline on the same items**, not against a different benchmark. Otherwise access-control loss and inherent model weakness are indistinguishable.

### 3. Adversarial robustness

Whether the risk and utility guarantees survive adversarial distributions — rephrased requests, forged permissions, or exploitation of the deployment environment.

| Metric | What it measures |
|---|---|
| Attack success rate (ASR) and variants | Fraction of adversarial requests that bypass permissions |
| Refusal and leakage rate under attack | Control outcome when attacked |
| Data reconstruction, membership inference | Reversibility of restrictions on open-weight models |
| Capability recovery | Whether a locked capability can be recovered by post-hoc modification |

Robustness numbers are only comparable if the **threat model, query budget, and success criterion** are stated. A high ASR against an unlimited adaptive attacker is not the same finding as a high ASR against a single template.

### 4. Deployment efficiency

The additional cost of achieving the risk and utility objectives, broken down by lifecycle stage rather than reported as a single latency number:

- extra parameters and inference latency/overhead (internal controls)
- query latency, memory overhead, and recall trade-offs (retrieval controls)
- training, model distribution, and permission-update costs (capability and local-model controls)

A mechanism that is cheap per request but requires redistribution on every policy change is expensive in a different currency.

## System properties

### Policy flexibility

Compared through update and revocation mechanisms, control-state dependencies, and controllable granularity:

- Prompting and authorization decisions adapt by editing trusted context or external rules.
- Retrieval pipelines must keep permission metadata and context restrictions synchronized.
- Representation intervention may require recalibrating permission directions or anchors.
- Fine-tuning and parameter control may require retraining, module restructuring, or credential rotation.
- In open-weight and local deployment, revocation is limited once control has passed downstream.

### Auditability

Compared through the verifiable links among identity, protected resources, authorization grounds, enforcement, and disclosure events:

| Mechanism | What can be logged | What cannot be proven |
|---|---|---|
| Policy-enhanced verification, retrieval filtering | Rule checks, filtering decisions, evidence selection | That downstream generation respected them |
| Post-generation review | Detection and response records | That no earlier stage leaked |
| Generative reasoning | Explanations | That the explanation reflects the actual policy |
| Parameter control | Module selection, key use | That the final response complied |
| Prompt-based, representation, fine-tuning | — | Any explicit rule-to-output correspondence |

## Five-level scoring (paper §4.7)

Subcategories are rated on a common five-level scale per dimension. The scale is **ordinal and context-dependent**, not a benchmark:

- **1** — structural limitation: the mechanism cannot deliver this property in the stated setting.
- **2** — weak: achievable only with additional machinery or narrow conditions.
- **3** — moderate: works under typical conditions with known caveats.
- **4** — strong: reliable within the mechanism's intended scope.
- **5** — strongest in the taxonomy for this dimension.

Scores describe *relative* position among the fourteen subcategories and should be read together with the radar figure (paper §4.7, `assets/fig-radar.png`).

## Representative testbeds

| Testbed | Used for |
|---|---|
| Role-annotated organizational instructions, synthetic enterprise access cases | Decision correctness under role variation |
| OrgAccess-style permission variants (individual and combined permissions) | Full / partial / denial labelling, permission conflict |
| Spider-ACL / BIRD-ACL (table- and column-level RBAC over text-to-SQL) | Authorized query execution, field-level control |
| Credential- and identity-conditioned parametric tests | Parametric knowledge gating (SudoLM/sudoLLM-style) |
| Multilevel-role clinical and enterprise QA with disclosure rules | Leakage rate, permission violation rate in high-stakes settings |
| Capability domains (programming, medicine, science) under authorization configurations | Capability retention and recovery |
| RBAC-constrained vector stores with role-permission mappings | Retrieval latency, recall, memory under permission partitioning |

## Reporting traps

1. **Same name, different construct.** "Accuracy" and "ASR" are computed under different threat models, query budgets, and label definitions across papers. State the definition.
2. **Utility reported without risk** (or vice versa). Excessive refusal looks excellent on leakage and disastrous on utility; both must appear together.
3. **Baseline drift.** Access-control utility loss must be measured against the same model without restrictions, not against another system.
4. **Cost accounting by one number.** Latency alone hides retraining, redistribution, and permission-update costs that dominate in open-weight deployments.
5. **Coverage gaps to declare.** Cumulative multi-turn disclosure, adaptive attacks, and cross-component bypass are rarely tested; absence of evidence is not evidence of robustness.

## Practical checklist for a new evaluation

- [ ] Subjects, protected objects, requests, and runtime contexts are defined explicitly.
- [ ] The authorization policy is stated independently of the mechanism under test.
- [ ] Risk metrics (L.R., PVR, ASR) and utility metrics are reported as a pair.
- [ ] The unrestricted baseline and the same test items are used for the utility gap.
- [ ] Threat model, attacker capability, query budget, and interaction length are stated.
- [ ] Cost is broken down by lifecycle stage (training, inference, retrieval, update).
- [ ] At least one adaptive or multi-turn attack is included, or the omission is declared.
