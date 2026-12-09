# Taxonomy of LLM Knowledge Access Control

A technical reference distilled from **Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques** (paper §4).

The taxonomy classifies work by **principal enforcement mechanism**, not by application domain. Two axes matter:

- **Substrate** — where the restriction physically lives: model parameters, hidden representations, input context, an external decision module, generation stream, or the retrieval pipeline.
- **Enforcement point** — when it takes effect: before the model (retrieval/prompt), during the forward pass (parameters/representations), during decoding, or after generation.

The six routes contain **fourteen subcategories**, which are the unit of comparison in the paper's §4.7 analysis.

| Route | Subcategories | Paper |
|---|---|---|
| 1. Parameter and representation control | Parameter control · Representation intervention | §4.1 |
| 2. Prompt-based control | Permission context injection · Instruction structuring | §4.2 |
| 3. Authorization decisions | Discriminative · Generative reasoning · Policy-enhanced verification | §4.3 |
| 4. Permission-conditioned fine-tuning | Explicit authorization conditions · Implicit authorization signals | §4.4 |
| 5. Permission-aware output control | In-generation intervention · Post-generation review | §4.5 |
| 6. Retrieval-pipeline control | Index and retrieval · Context construction · Derived disclosure | §4.6 |

---

## 1. Parameter and Representation Control

**Substrate:** model internals. **Enforcement:** at inference, through parameter selection or hidden-state intervention.

This route assumes the operator controls the weights. It is the only family that can constrain *parametric* knowledge without an external filter, and therefore the only one usable when the model must run offline or be distributed.

### 1.1 Parameter Control

**Mechanism.** Authorization decisions are mapped onto available model components or computation paths — which module loads, which experts route, whether a locked parameter set decrypts. Access to parametric knowledge and task capability is restricted structurally rather than by content inspection.

Three implementation patterns:

| Pattern | How it works | Representative work |
|---|---|---|
| Module composition | Knowledge domains, data partitions, or capabilities become independent modules (adapters, LoRA) that are selected, combined, or disabled per subject | IFC (adapter experts per security domain with permission-aware gating); permission- and relevance-aware LoRA selection; pluggable document-level LoRA; Nested Least-Privilege Networks (rank indexing); SecureLLM (isolated-domain models after credential verification); DOMBA (per-access-level submodels with min-bounded probability aggregation) |
| Expert routing | Permissions constrain which experts and computation paths participate in inference | FlexOLMo (independently trained experts, selective inference by license); Policy-Masked Private Experts (permission masks applied before routing, auditable and reversible) |
| Weight locking | Keys, encryption, or structural transformation make parameters usable only under authorized conditions | SECNEURON (task-related neurons + attribute-based policies + selective decryption); tiered language models (keys switch the computation structure of the same open weights) |

**Strengths.** Explicit, structural restriction; no dependence on prompt compliance; works with open-weight and local deployment.

**Costs and failure modes.** Granularity stops at capabilities or coarse parameter functions — not facts, fields, or passages. Activating or merging adapters across permission domains causes interference, and legitimate task performance degrades as the number of domains grows. Once weights are distributed, revocation is largely infeasible.

### 1.2 Representation Intervention

**Mechanism.** Authorization states are mapped to constraints on inference-time hidden representations: shifts, projections, gates, or reference-state guidance limit the activation and disclosure of unauthorized knowledge.

| Pattern | How it works | Representative work |
|---|---|---|
| Permission subspace | Differences across authorization conditions are modelled as a permission-sensitive subspace used to shift, project, or gate hidden states | PERMIT (reports that hidden-state differences are separable and concentrated in a few directions; suppresses unauthorized disclosure without one model per domain) |
| Activation anchor guidance | Representative internal states for each condition serve as anchors; deviation from authorized anchors signals risk, and multi-anchor guidance steers activations back | AAAC (finds distinct geometric clusters per permission, builds anchors from a few samples, supports multiclass control without fine-tuning) |
| Concept-direction steering | Directions tied to semantics, behaviours, or capabilities are strengthened, suppressed, or redirected, with direction and strength bound to trusted permissions | Contrastive-vector steering applied to sensitive capabilities, category-level safety guidance, and personality control |

**Strengths.** Cheapest internal mechanism; no per-domain model; intervenes at generation time, so policy can be recalibrated without retraining the base model.

**Costs and failure modes.** Separable representations do not guarantee a stable authorization boundary — protected knowledge can re-emerge along other directions or reasoning paths. Effectiveness depends on training coverage and on anchors remaining stable across requests.

---

## 2. Prompt-Based Control

**Substrate:** input context. **Enforcement:** before and during inference, through what the model is told.

No weight changes, so policy updates are cheap and black-box services remain usable. The cost is that enforcement rests on instruction following.

### 2.1 Permission Context Injection

**Mechanism.** External authentication and authorization results are expressed in the prompt: roles, permission levels, resource domains and sensitivity, disclosure granularity, purpose, and refusal conditions.

**Representative work.** Role-Aware LLMs (organizational roles in model input); Permissioned LLMs (security-domain identifiers select inference-time LoRA adapters — enforcement actually happens in parameter routing); role + schema + table/column policy prompts for text-to-SQL (Klisura et al.); ERP object metadata and role-based filters (Gupta and Sahoo); Chain-of-Authorization (explicit subject/evidence/target-permission structure); NeMo Guardrails (policy conveyance and orchestration); Encrypted Prompt (permissions travel with the request and generated API calls are externally verified).

**Strengths.** Fastest route to a working prototype; integrates with existing IAM and prompt assembly; no training.

**Costs and failure modes.** Vulnerable to contextual interference, prompt injection, and permission-context spoofing. A model that is told its permissions can be told different ones.

### 2.2 Instruction Structuring

**Mechanism.** Trusted control information is separated from untrusted input so that instruction override, permission spoofing, and access-control bypass become harder.

| Pattern | How it works | Representative work |
|---|---|---|
| Fixed-boundary separation | Trusted permission context is structurally distinguished from untrusted data (delimiters, reserved fields, trusted front-end filtering, structured instruction tuning) | StruQ (structured query interface with reserved delimiters and structured fine-tuning); Spotlighting (boundary delimiters, repeated in-text markers, encoding) |
| Dynamic tag authentication | Per-request, hard-to-predict markers resist copying and trust-boundary spoofing | FATH (hash tags derived from dynamic states, rule-based extraction of tag-matching results); Prompt Fencing (cryptographically signed metadata on prompt segments, externally verified); Polymorphic Prompt Assembling (randomized delimiters and dynamic assembly) |

**Strengths.** The main practical defence against prompt injection; composes with any other route.

**Costs and failure modes.** Structuring strengthens the boundary but does not itself carry authorization semantics — it must be paired with a mechanism that decides *what* is authorized.

---

## 3. Authorization Decisions

**Substrate:** an external decision module. **Enforcement:** upstream of generation; the decision is consumed by another stage.

This route decouples "is this permitted?" from "produce an answer", which is what makes it auditable and reusable across enforcement points.

### 3.1 Discriminative Decisions

**Mechanism.** Permissions, requests, object attributes, policies, and context are mapped to labels such as permit, partial permit, and deny, enabling threshold calibration and offline evaluation.

**Representative work.** Role-Aware LLMs (BERT classifier plus fine-tuned LLM for binary role authorization, compared against role-conditioned generation); OrgAccess (organizational permissions and natural-language requests → full/partial/denial, evaluated under individual and combined permissions); hidden-state linear probes with probability calibration for authorization-state detection and refusal guidance.

**Strengths.** Cheap, measurable, threshold-tunable; produces a decision record that supports audit.

**Costs and failure modes.** Overlapping or conflicting permissions degrade accuracy; decision quality is bounded by how well permissions were modelled in the first place.

### 3.2 Generative Reasoning

**Mechanism.** The model produces decision rationales, permission recommendations, or candidate operations that are then verified or enforced.

**Representative work.** Personalized privacy decisions derived from natural-language preferences, app permission requests, and context, with low-confidence cases escalated to the user; generator–verifier architectures that check a candidate SQL statement's table and column permissions; multimodal RAG extraction of organizational ownership and resource information; staged policy analysis (subject validity, data classification, purpose, compliance, risk) producing permit/deny/conditional outcomes with explanations, constrained by deterministic policy gates and default-deny rules.

**Strengths.** Handles policies expressed in natural language; produces human-readable justification; can propose actions as well as labels.

**Costs and failure modes.** A rationale is not verifiable evidence of authorization. Natural-language preferences are not formal policies; unconstrained generation can rationalize an unauthorized decision.

### 3.3 Policy-Enhanced Verification

**Mechanism.** Authorization is strengthened by external policy evidence or independent checks rather than by the generator's own judgement.

**Representative work.** PolicyBank (tool-level policy interpretations updated from test feedback — explicitly not a substitute for a formal policy); table- and column-level permission verification of candidate SQL; DePLOI/IBAC-DB (checks consistency between policy intent and database implementation); belief–desire–intention agents making traceable decisions under explicit rules in multimodal RAG.

**Strengths.** The strongest audit story among the three decision subcategories; detects policy–implementation drift.

**Costs and failure modes.** Inherits every weakness of the external policy artifact; adds a policy-maintenance burden.

---

## 4. Permission-Conditioned Fine-Tuning

**Substrate:** weights, obtained by training. **Enforcement:** at inference, but learned rather than configured.

Authorization signals are internalized so the model behaves differently without being reminded. This trades flexibility for robustness.

### 4.1 Explicit Authorization Conditions

**Mechanism.** Roles, resource permissions, and rules are incorporated into supervised fine-tuning, preference optimization, or parameter-efficient training to learn permission-dependent responses and authorization reasoning.

**Representative work.** LoRA fine-tuning for organizational roles, sensitivity rules, and table/column-level RBAC; Contextual Candour (GRPO-optimized graduated disclosure across permission levels); Chain-of-Authorization (decisions learned from structured reasoning traces via SFT); TDFA (semantic screening plus reinforcement fine-tuning for field-level authorization inference); LLMAC (access-decision models trained with permission labels and policy explanations).

**Strengths.** Removes reliance on temporary inference-time instructions; constrains parametric disclosure at the source; behaviour survives prompt noise.

**Costs and failure modes.** Requires training data and periodic retraining; restricting unauthorized capabilities can impair authorized knowledge and related tasks, and repeated tuning degrades existing capabilities.

### 4.2 Implicit Authorization Signals

**Mechanism.** Permission conditions are kept implicit — random keys, identity cues, or special tokens — so the model learns a signal-to-privilege mapping. Only requests carrying the signal unlock restricted knowledge.

**Representative work.** SudoLM (random token sequences as SUDO keys; without a key the model refuses or uses public knowledge only); sudoLLM (multirole behaviour learned from subtle user-specific signals); password- and feature-locking mechanisms; adjacent work on instructional fingerprinting, trigger-based alignment, and conditional safety behaviour.

**Strengths.** Implicit conditions are hard to guess and resist plaintext permission spoofing; reduces susceptibility to prompt injection.

**Costs and failure modes.** Credential leakage and signal guessing remain possible; coverage is limited to trained signals; the mechanism sits close to backdoor behaviour, so provenance and auditability are weak.

---

## 5. Permission-Aware Output Control

**Substrate:** the generation stream and the delivered response. **Enforcement:** during decoding or immediately before delivery.

The last line of defence. It assumes no other stage can be fully trusted, so it inspects what is actually about to be said.

### 5.1 In-generation Intervention

**Mechanism.** Enforcement moves into response formation: candidate tokens, internal representations, or generation trajectories are constrained.

**Representative work.** Distribution combination and constrained search over decoding (DExperts-style experts, NeuroLogic-style constrained decoding, reference-distribution restrictions); concept features and control prefixes steering generation trajectories; streaming controls that combine risk detection with buffering, rollback, or early blocking (CARE, PlugGuard); iterative generation adjusted through energy constraints and denoising optimization.

**Strengths.** Prevents the unauthorized content from ever being produced; lower latency than post-hoc review.

**Costs and failure modes.** Adds online cost; can degrade fluency. Effectiveness depends entirely on how authorization conditions are mapped onto generation constraints — a mapping that is rarely explicit.

### 5.2 Post-generation Review

**Mechanism.** Unauthorized content is identified before delivery using trusted identity, protected-object attributes, and policies, then blocked, redacted, reduced, or rewritten.

**Representative work.** Rules and entity recognition for explicit restricted information; context-sensitive disclosure checks that depend on information holders, access purpose, and context (RedactionBench); role-aware retrieval, fact checking, and risk classification (ARBITER, Llama Guard, Aegis2, FlexGuard); downstream handling by blocking, redaction, reduced disclosure, or rewriting (SafeGPT, NeMo Guardrails).

**Strengths.** Easiest to update and audit independently; handles explicit restricted strings reliably.

**Costs and failure modes.** Effectiveness is bounded by semantic recognition of authorization violations; a paraphrase that never repeats the protected string can pass.

---

## 6. Retrieval-Pipeline Control

**Substrate:** the external knowledge pipeline. **Enforcement:** before the model sees the content, and again on what the pipeline emits.

The only route whose protected objects retain explicit resource boundaries. That is why fine-grained, IAM-compatible control is realistic here and hard elsewhere.

### 6.1 Index and Retrieval Control

**Mechanism.** Documents, passages, or fields are filtered by subject and resource permissions before entering model context.

**Representative work.** Role- and metadata-based filtering for patient records and fine-grained resources; local policy checks in federated settings; native IAM, authorization-first retrieval, and multitenant policy gates; GAC (permission-related vector representations restricting retrieval); HoneyBee (RBAC-aware dynamic index partitioning for efficient authorized retrieval); SecureRAG (attribute-based encryption) and PrivRAG (attribute-policy trees).

**Strengths.** Fine granularity; reuses existing enterprise permissions; revocation is a metadata operation, not a model operation.

**Costs and failure modes.** Depends on permission metadata being complete and synchronized with the index; a resource-level filter says nothing about what can be inferred from the retrieved set.

### 6.2 Context Construction

**Mechanism.** After resource authorization, passages, fields, and representations are restricted to the authorized granularity and to minimum necessary disclosure.

**Representative work.** Private-RAG (session authorization attributes and security metadata, then trimming, masking, or summarizing evidence by relevance and sensitivity); ContextGuard-RAG (contextual norms over senders, recipients, and transmission principles for evidence selection and reranking); SICG (Sensitive Information Control Gate redacting passages before prompt assembly by role and sensitivity); SD-RAG (selective disclosure before generation).

**Strengths.** Controls the *amount* disclosed, not only the source; compatible with summarization-heavy pipelines.

**Costs and failure modes.** Summaries can still leak through aggregation; aggressive trimming trades away authorized utility.

### 6.3 Derived Disclosure Control

**Mechanism.** Checks whether information disclosed after retrieval, combination, cross-component propagation, and generation still respects subject permissions and transmission constraints.

**Representative work.** Data-derivation lineage with verification of a requester's access to the source fields behind a result; generation firewalls combining contextual-integrity norms with inference checks across passages (ContextGuard-RAG); inference-leakage budgets and constrained declassification for repeated release (OCELOT); inter-agent delivery constrained by recipient permissions and transmission conditions (CI-RELAY).

**Strengths.** The only subcategory that addresses aggregation, repeated release, and multi-agent propagation directly.

**Costs and failure modes.** Hard to specify and test; cumulative multi-turn leakage, adaptive attacks, and cross-component bypass remain largely unmeasured.

---

## Cross-cutting design questions

1. **Where should enforcement live?** The earlier the stage, the cheaper the defence but the coarser the object. Retrieval control gives fine granularity; parameter control gives strong enforcement but coarse units; output control catches what earlier stages miss at the highest online cost.
2. **How is permission represented?** Explicit policy artifacts (retrieval, authorization decisions) are auditable and updatable. Learned signals (fine-tuning, representation) are robust but opaque and slow to revoke.
3. **How does revocation propagate?** Sessions, caches, indexes, adapters, and distributed weights each fail differently. Permission changes that do not traverse all of them leave residual privilege.
4. **What evidence exists for audit?** Rule checks, filtering logs, and evidence selection are verifiable; a model-generated rationale is not.
5. **What does it cost over the lifecycle?** Training and distribution costs are paid once and unevenly; detection and verification costs are paid on every request.

## Selection heuristics

| Requirement | Prefer | Why |
|---|---|---|
| Fine-grained control over existing enterprise resources | Retrieval-pipeline control | Resource boundaries and IAM reuse |
| Offline or open-weight deployment | Parameter control, weight locking, representation intervention | No external enforcement point |
| Rapid policy iteration, no retraining | Prompt-based control + authorization decisions | Policy lives outside the model |
| Stable per-role behaviour with noisy prompts | Permission-conditioned fine-tuning (explicit conditions) | Behaviour internalized |
| Defence against prompt injection | Instruction structuring + retrieval enforcement | Boundary plus object-level check |
| Repeated release, aggregation, multi-agent flow | Derived disclosure control | Source-level permission is insufficient |
| Auditable decisions | Discriminative or policy-enhanced verification | Produces a checkable decision record |

## How the routes compose

The routes are complementary, and mature designs stack them: an authorization decision module (route 3) feeds retrieval filtering (route 6.1), whose output is assembled under context-construction rules (route 6.2), with instruction structuring (route 2.2) protecting the prompt boundary and post-generation review (route 5.2) as the final check. The survey's position is that **no single route is sufficient**, and that the weak link is usually the hand-off between stages rather than any individual mechanism.
