---
title: "SAGAI-MID: A Generative AI-Driven Middleware for Dynamic Runtime Interoperability"
authors: ["Oliver Aleksander Larsen","Mahyar T. Moghaddam"]
venue: "SAGAI 2026 Workshop at IEEE ICSA 2026"
year: 2026
status: "Published"
doi: "10.1109/icsa-c68850.2026.00090"
arxiv: "2603.28731"
canonical: "https://oalarsen.com/papers/sagai-mid/"
bibtex: "https://oalarsen.com/papers/sagai-mid/citation.bib"
csl_json: "https://oalarsen.com/papers/sagai-mid/citation.csl.json"
ris: "https://oalarsen.com/papers/sagai-mid/citation.ris"
keywords: ["software architecture","interoperability","large language models","generative AI","middleware","schema matching","runtime adaptation"]
orcids: [{"name":"Oliver Aleksander Larsen","orcid":"https://orcid.org/0009-0003-6944-2560"},{"name":"Mahyar T. Moghaddam","orcid":"https://orcid.org/0000-0001-5028-7546"}]
---

# SAGAI-MID: A Generative AI-Driven Middleware for Dynamic Runtime Interoperability

- Canonical: https://oalarsen.com/papers/sagai-mid/
- Authors: Oliver Aleksander Larsen ([ORCID](https://orcid.org/0009-0003-6944-2560)), Mahyar T. Moghaddam ([ORCID](https://orcid.org/0000-0001-5028-7546))
- Year: 2026
- Venue: SAGAI 2026 Workshop at IEEE ICSA 2026
- Status: Published in the 2026 IEEE ICSA Companion (ICSA-C) proceedings on IEEE Xplore
- arXiv: https://arxiv.org/abs/2603.28731
- DOI: https://doi.org/10.1109/icsa-c68850.2026.00090
- IEEE Xplore: https://ieeexplore.ieee.org/document/11641235
- PDF: https://oalarsen.com/papers/sagai-mid/paper.pdf
- Code: https://github.com/Oliver1703dk/sagai-mid

## Cite this

[BibTeX](https://oalarsen.com/papers/sagai-mid/citation.bib) · [CSL-JSON](https://oalarsen.com/papers/sagai-mid/citation.csl.json) · [RIS](https://oalarsen.com/papers/sagai-mid/citation.ris) · [Markdown](https://oalarsen.com/papers/sagai-mid/index.md)

Larsen, O. A., & Moghaddam, M. T. (2026). SAGAI-MID: A Generative AI-Driven Middleware for Dynamic Runtime Interoperability. In 2026 IEEE 23rd International Conference on Software Architecture Companion (ICSA-C) (pp. 485-492). IEEE. https://doi.org/10.1109/icsa-c68850.2026.00090

```bibtex
@inproceedings{larsen2026sagaimid,
  title     = {SAGAI-MID: A Generative AI-Driven Middleware
               for Dynamic Runtime Interoperability},
  author    = {Larsen, Oliver Aleksander and
               Moghaddam, Mahyar T.},
  booktitle = {2026 IEEE 23rd International Conference on Software Architecture Companion (ICSA-C)},
  year      = {2026},
  doi       = {10.1109/icsa-c68850.2026.00090},
  publisher = {IEEE},
  pages     = {485--492},
  eprint    = {2603.28731},
  archiveprefix = {arXiv},
  primaryclass  = {cs.SE}
}
```

## TL;DR

At IEEE ICSA 2026, SAGAI-MID resolves schema mismatches at runtime. Across 10 scenarios, CODEGEN averaged 0.83 pass@1 versus 0.77 for DIRECT.

## Keywords

software architecture, interoperability, large language models, generative AI, middleware, schema matching, runtime adaptation

## Key Findings & Evaluation Scope

- The evaluation covered 10 scenarios across REST, IoT and GraphQL using six models from two providers.
- The best configuration reached 0.90 pass@1. CODEGEN and DIRECT averaged 0.83 and 0.77 respectively.
- Costs varied by over 30x across models. The cheapest model was also the most accurate.

## Abstract

Modern distributed systems integrate heterogeneous services, REST APIs with different schema versions, GraphQL endpoints, and IoT devices with proprietary payloads that suffer from persistent schema mismatches. Traditional static adapters require manual coding for every schema pair and cannot handle novel combinations at runtime. We present SAGAI-MID, a FastAPI-based middleware that uses large language models (LLMs) to dynamically detect and resolve schema mismatches at runtime. The system employs a five-layer pipeline: hybrid detection (structural diff plus LLM semantic analysis), dual resolution strategies (per-request LLM transformation and LLM-generated reusable adapter code), and a three-tier safeguard stack (validation, ensemble voting, rule-based fallback). We frame the architecture through Bass et al.'s interoperability tactics, transforming them from design-time artifacts into runtime capabilities. We evaluate SAGAI-MID on 10 interoperability scenarios spanning REST version migration, IoT-to-analytics bridging, and GraphQL protocol conversion across six LLMs from two providers. The best-performing configuration achieves 0.90 pass@1 accuracy. The CODEGEN strategy consistently outperforms DIRECT (0.83 vs 0.77 mean pass@1), while cost varies by over 30x across models with no proportional accuracy gain; the most accurate model is also the cheapest. We discuss implications for software architects adopting LLMs as runtime architectural components.

## FAQs

### How does SAGAI-MID resolve schema mismatches?

SAGAI-MID uses schema extraction, hybrid mismatch detection, LLM-based resolution (via direct transformation or code generation), and a three-tier safeguard stack for validation.

### What accuracy does SAGAI-MID achieve?

The best LLM configuration achieves 0.90 pass@1 accuracy across 10 diverse interoperability scenarios. CODEGEN consistently outperforms DIRECT (0.83 vs 0.77 mean pass@1).

## Related Research

- [RAD-AI: Rethinking Architecture Documentation for AI-Augmented Ecosystems](https://oalarsen.com/papers/rad-ai/)
- [Hybrid Large-Language-Model Meal Recommender System for Athletes: A Short Communication](https://oalarsen.com/papers/meal-recommender/)
- [Edge-Based Standing-Water Detection via FSM-Guided Tiering and Multi-Model Consensus](https://oalarsen.com/papers/flood-detection/)
