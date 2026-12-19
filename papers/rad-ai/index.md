---
title: "RAD-AI: Rethinking Architecture Documentation for AI-Augmented Ecosystems"
authors: ["Oliver Aleksander Larsen","Mahyar T. Moghaddam"]
venue: "ANGE 2026 Workshop at IEEE ICSA 2026"
year: 2026
status: "Published"
doi: "10.1109/icsa-c68850.2026.00054"
arxiv: "2603.28735"
canonical: "https://oalarsen.com/papers/rad-ai/"
bibtex: "https://oalarsen.com/papers/rad-ai/citation.bib"
csl_json: "https://oalarsen.com/papers/rad-ai/citation.csl.json"
ris: "https://oalarsen.com/papers/rad-ai/citation.ris"
keywords: ["software architecture","architecture documentation","AI-augmented systems","arc42","C4 model","EU AI Act","machine learning","architecture decision records","ecosystems"]
orcids: [{"name":"Oliver Aleksander Larsen","orcid":"https://orcid.org/0009-0003-6944-2560"},{"name":"Mahyar T. Moghaddam","orcid":"https://orcid.org/0000-0001-5028-7546"}]
---

# RAD-AI: Rethinking Architecture Documentation for AI-Augmented Ecosystems

- Canonical: https://oalarsen.com/papers/rad-ai/
- Authors: Oliver Aleksander Larsen ([ORCID](https://orcid.org/0009-0003-6944-2560)), Mahyar T. Moghaddam ([ORCID](https://orcid.org/0000-0001-5028-7546))
- Year: 2026
- Venue: ANGE 2026 Workshop at IEEE ICSA 2026
- Status: Published in the 2026 IEEE ICSA Companion (ICSA-C) proceedings on IEEE Xplore
- arXiv: https://arxiv.org/abs/2603.28735
- DOI: https://doi.org/10.1109/icsa-c68850.2026.00054
- IEEE Xplore: https://ieeexplore.ieee.org/document/11641201
- PDF: https://oalarsen.com/papers/rad-ai/paper.pdf
- Code: https://github.com/Oliver1703dk/RAD-AI

## Cite this

[BibTeX](https://oalarsen.com/papers/rad-ai/citation.bib) · [CSL-JSON](https://oalarsen.com/papers/rad-ai/citation.csl.json) · [RIS](https://oalarsen.com/papers/rad-ai/citation.ris) · [Markdown](https://oalarsen.com/papers/rad-ai/index.md)

Larsen, O. A., & Moghaddam, M. T. (2026). RAD-AI: Rethinking Architecture Documentation for AI-Augmented Ecosystems. In 2026 IEEE 23rd International Conference on Software Architecture Companion (ICSA-C) (pp. 229-236). IEEE. https://doi.org/10.1109/icsa-c68850.2026.00054

```bibtex
@inproceedings{larsen2026radai,
  title     = {RAD-AI: Rethinking Architecture Documentation
               for AI-Augmented Ecosystems},
  author    = {Larsen, Oliver Aleksander and
               Moghaddam, Mahyar T.},
  booktitle = {2026 IEEE 23rd International Conference on Software Architecture Companion (ICSA-C)},
  year      = {2026},
  doi       = {10.1109/icsa-c68850.2026.00054},
  publisher = {IEEE},
  pages     = {229--236},
  eprint    = {2603.28735},
  archiveprefix = {arXiv},
  primaryclass  = {cs.SE}
}
```

## TL;DR

A backward-compatible extension of arc42 and C4 for AI-augmented ecosystems, increasing EU AI Act Annex IV documentation addressability from ~36% to ~93%, validated on Uber Michelangelo and Netflix Metaflow.

## Keywords

software architecture, architecture documentation, AI-augmented systems, arc42, C4 model, EU AI Act, machine learning, architecture decision records, ecosystems

## Key Findings & Evaluation Scope

- RAD-AI adds eight sections to arc42 and three diagram extensions to C4.
- Six practitioners rated mean Annex IV addressability at approximately 93%, up from 36%. This preliminary assessment measures documentation coverage.
- The comparison examined Uber Michelangelo and Netflix Metaflow.

## Abstract

AI-augmented ecosystems (interconnected systems where multiple AI components interact through shared data and infrastructure) are becoming the architectural norm for smart cities, autonomous fleets, and intelligent platforms. Yet the architecture documentation frameworks practitioners rely on, arc42 and the C4 model, were designed for deterministic software and cannot capture probabilistic behavior, data-dependent evolution, or dual ML/software lifecycles. This gap carries regulatory consequence: the EU AI Act (Regulation 2024/1689) mandates technical documentation through Annex IV that no existing framework provides structured support for, with enforcement for high-risk systems beginning August 2, 2026. We present RAD-AI, a backward-compatible extension framework that augments arc42 with eight AI-specific sections and C4 with three diagram extensions, complemented by a systematic EU AI Act Annex IV compliance mapping. A regulatory coverage assessment with six experienced software-architecture practitioners provides preliminary evidence that RAD-AI increases Annex IV addressability from approximately 36% to 93% (mean rating) and demonstrates substantial improvement over existing frameworks. Comparative analysis on two production AI platforms (Uber Michelangelo, Netflix Metaflow) captures eight additional AI-specific concerns missed by standard frameworks and demonstrates that documentation deficiencies are structural rather than domain-specific. An illustrative smart mobility ecosystem case study reveals ecosystem-level concerns, including cascading drift and differentiated compliance obligations, that are invisible under standard notation.

## FAQs

### What is the best architecture documentation framework for AI systems?

RAD-AI extends arc42 and C4, two of the most widely adopted frameworks, with AI-specific sections and diagrams, making it backward-compatible with existing documentation practices.

### How does RAD-AI address EU AI Act compliance?

RAD-AI maps its documentation sections directly to EU AI Act Annex IV requirements, improving addressability from ~36% (vanilla arc42/C4) to ~93%.

### What case studies validate RAD-AI?

We evaluated RAD-AI on two production ML platforms: Uber Michelangelo and Netflix Metaflow, demonstrating practical applicability at scale.

## Related Research

- [SAGAI-MID: A Generative AI-Driven Middleware for Dynamic Runtime Interoperability](https://oalarsen.com/papers/sagai-mid/)
- [Mining Architectural Quality Under Agentic AI Adoption: A Causal Study of Java Repositories](https://oalarsen.com/papers/agentic-ai-architecture/)
- [Persona-as-Configuration: Generative Stakeholder Reporting for Agricultural Floods](https://oalarsen.com/papers/persona-as-configuration/)
