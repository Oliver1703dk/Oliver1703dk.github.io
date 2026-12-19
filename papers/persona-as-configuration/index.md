---
title: "Persona-as-Configuration: Generative Stakeholder Reporting for Agricultural Floods"
authors: ["Oliver Aleksander Larsen","Tiziano Santilli","Francesco Daghero","Mahyar T. Moghaddam"]
venue: "CASA 2026 Workshop at ECSA 2026"
year: 2027
status: "Published"
doi: "10.1007/978-3-032-39143-8_12"
arxiv: "2607.17774"
canonical: "https://oalarsen.com/papers/persona-as-configuration/"
bibtex: "https://oalarsen.com/papers/persona-as-configuration/citation.bib"
csl_json: "https://oalarsen.com/papers/persona-as-configuration/citation.csl.json"
ris: "https://oalarsen.com/papers/persona-as-configuration/citation.ris"
keywords: ["software architecture","generative AI","persona pattern","trust boundary","audit","cyber-physical systems","edge decision logs"]
orcids: [{"name":"Oliver Aleksander Larsen","orcid":"https://orcid.org/0009-0003-6944-2560"},{"name":"Mahyar T. Moghaddam","orcid":"https://orcid.org/0000-0001-5028-7546"}]
---

# Persona-as-Configuration: Generative Stakeholder Reporting for Agricultural Floods

- Canonical: https://oalarsen.com/papers/persona-as-configuration/
- Authors: Oliver Aleksander Larsen ([ORCID](https://orcid.org/0009-0003-6944-2560)), Tiziano Santilli, Francesco Daghero, Mahyar T. Moghaddam ([ORCID](https://orcid.org/0000-0001-5028-7546))
- Year: 2027
- Venue: CASA 2026 Workshop at ECSA 2026
- Status: Published in Springer LNCS (Software Architecture. ECSA 2026 Tracks and Workshops), pages 115-131. Talk: 8 September 2026, 11:40, Bolzano.
- arXiv: https://arxiv.org/abs/2607.17774
- DOI: https://doi.org/10.1007/978-3-032-39143-8_12
- Springer: https://link.springer.com/chapter/10.1007/978-3-032-39143-8_12
- PDF: https://oalarsen.com/papers/persona-as-configuration/paper.pdf
- Code: https://github.com/Oliver1703dk/generative-reporting-for-agricultural-floods

## Cite this

Published online by Springer in 2026 as part of the LNCS 2027 proceedings volume; cite with the 2027 LNCS print year.

[BibTeX](https://oalarsen.com/papers/persona-as-configuration/citation.bib) · [CSL-JSON](https://oalarsen.com/papers/persona-as-configuration/citation.csl.json) · [RIS](https://oalarsen.com/papers/persona-as-configuration/citation.ris) · [Markdown](https://oalarsen.com/papers/persona-as-configuration/index.md)

Larsen, O. A., Santilli, T., Daghero, F., & Moghaddam, M. T. (2027). Persona-as-Configuration: Generative Stakeholder Reporting for Agricultural Floods. In ECSA 2026 (pp. 115-131). Springer. https://doi.org/10.1007/978-3-032-39143-8_12

```bibtex
@inproceedings{larsen2027persona,
  title     = {Persona-as-Configuration: Generative Stakeholder
               Reporting for Agricultural Floods},
  author    = {Larsen, Oliver Aleksander and
               Santilli, Tiziano and
               Daghero, Francesco and
               Moghaddam, Mahyar T.},
  booktitle = {Software Architecture. ECSA 2026 Tracks and Workshops},
  series    = {Lecture Notes in Computer Science},
  pages     = {115--131},
  volume    = {16991},
  year      = {2027},
  publisher = {Springer},
  doi       = {10.1007/978-3-032-39143-8_12},
  isbn      = {978-3-032-39143-8},
  eprint    = {2607.17774},
  archiveprefix = {arXiv},
  primaryclass  = {cs.SE}
}
```

## TL;DR

An architectural pattern that keeps LLM stakeholder reports out of the flood-detection control plane: the generative layer is read-only, and each stakeholder is a versioned prompt template. Expert review rated it favourably on ISO/IEC 25010, with strongest agreement on separation of concerns.

## Keywords

software architecture, generative AI, persona pattern, trust boundary, audit, cyber-physical systems, edge decision logs

## Key Findings & Evaluation Scope

- The dashboard reads decision logs without writing back to the flood detector.
- Versioned prompt templates adapt reports for different stakeholders.
- Experts reviewed five quality dimensions. Evaluation with agricultural stakeholders remains future work.

## Abstract

Cyber-physical systems built on deterministic edge inference, such as on-vehicle flood detection for agricultural fields, produce structured decision logs that must be interpreted differently by heterogeneous stakeholders. Pairing such systems with large language models (LLMs) to generate stakeholder-specific reports introduces a tension: the generative layer is non-deterministic, while the edge plane must remain replayable and auditable. We propose an architectural pattern resting on two invariants: unidirectional consumption, in which the generative layer is a strict read-only consumer of the deterministic plane and never writes back, and persona-as-configuration, in which stakeholder adaptation is a versioned prompt-template artifact rather than runtime improvisation. We instantiate the pattern as a context-aware dashboard layer over the JSON decision logs of a previously published edge-based standing-water detection system, and analyse how the integration boundary admits standard generative-reliability mitigations as configuration- or middleware-level extension points. A structured expert review rated the pattern favourably across five ISO/IEC 25010-aligned quality dimensions, with strongest agreement on separation of concerns. End-user evaluation with agricultural stakeholders is planned for future work.

## FAQs

### What is persona-as-configuration?

Stakeholder adaptation is treated as a versioned prompt-template artifact rather than runtime improvisation. Each of six stakeholders (farmers, agronomists, farm managers, government agencies, insurers, decision-makers) maps to a first-class configuration element.

### How does the LLM stay out of the flood detection system?

Unidirectional consumption: the generative layer is a strict read-only consumer of the deterministic edge plane and never writes back, so LLM non-determinism cannot compromise replayability or audit.

### How was the pattern evaluated?

A structured expert review rated it favourably across five ISO/IEC 25010-aligned quality dimensions, with strongest agreement on separation of concerns. End-user evaluation with agricultural stakeholders is planned for future work.

## Related Research

- [Edge-Based Standing-Water Detection via FSM-Guided Tiering and Multi-Model Consensus](https://oalarsen.com/papers/flood-detection/)
- [RAD-AI: Rethinking Architecture Documentation for AI-Augmented Ecosystems](https://oalarsen.com/papers/rad-ai/)
