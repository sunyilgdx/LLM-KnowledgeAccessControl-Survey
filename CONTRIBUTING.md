# Contributing

Thanks for helping improve this survey and its companion reference.

## What belongs here

Papers are in scope when they contribute a **mechanism** that maps to one of the fourteen subcategories (see [docs/taxonomy.md](./docs/taxonomy.md)). Out of scope:

- Position papers, blog posts, and product announcements without an evaluated mechanism.
- Work that only applies access control concepts without enforcing anything.
- Pure benchmarks or datasets — unless they define an evaluation protocol for KAC.

## Suggesting a paper

Open an issue titled `[Paper] <short title>` and include:

```
Title:
Authors:
Year / venue:
Link (DOI, arXiv, or publisher page):
Route:            # e.g. 6. Retrieval-pipeline control
Subcategory:      # e.g. 6.3 Derived disclosure control
Mechanism:        # one sentence: what is restricted, where, and how
Why it is missing: # one sentence
```

If you are adding several papers, one issue per paper keeps the review tractable.

## Correcting the taxonomy

Structural suggestions are welcome and are reviewed more carefully than additions. Please state:

1. which subcategory you believe is mis-assigned, and why the current assignment fails;
2. whether your proposal keeps the six routes **mutually exclusive** at the level of principal mechanism;
3. which existing papers would move, and what the move reveals.

A taxonomy change that requires re-assigning many papers is usually a sign that the granularity is wrong; say so explicitly if you think that is the case.

## Correcting the text

Typos, broken references, and factual errors in [README.md](./README.md), [README.zh-CN.md](./README.zh-CN.md), or `docs/` can go straight to a pull request. Please keep pull requests single-purpose and describe the change in one sentence.

## Reusing figures

Figures in `assets/` are released under CC BY-NC-ND 4.0. Sharing with attribution to this survey is allowed; commercial use, adaptation, and republication require written permission. For the canonical versions with vector quality, use the PDFs in this repository.

## Review criteria

Maintainers check three things before merging:

1. **Evidence** — the claimed mechanism is described in the paper, not inferred from the abstract.
2. **Placement** — the subcategory assignment follows the principal enforcement mechanism, not the application domain.
3. **Consistency** — the addition does not duplicate an existing entry under a different name.

## Code of conduct

Be specific and technical. Critique mechanisms, not authors.
