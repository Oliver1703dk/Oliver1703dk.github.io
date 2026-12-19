---
title: "Mining Architectural Quality Under Agentic AI Adoption: A Causal Study of Java Repositories"
authors: ["Oliver Aleksander Larsen","Mahyar T. Moghaddam"]
venue: "Euromicro SEAA 2026"
year: 2027
status: "Published"
doi: "10.1007/978-3-032-36587-3_34"
arxiv: "2606.13298"
canonical: "https://oalarsen.com/papers/agentic-ai-architecture/"
bibtex: "https://oalarsen.com/papers/agentic-ai-architecture/citation.bib"
csl_json: "https://oalarsen.com/papers/agentic-ai-architecture/citation.csl.json"
ris: "https://oalarsen.com/papers/agentic-ai-architecture/citation.ris"
keywords: ["agentic AI","vibe coding","AI coding tools","architectural smells","repository mining","causal inference","difference-in-differences","software architecture"]
orcids: [{"name":"Oliver Aleksander Larsen","orcid":"https://orcid.org/0009-0003-6944-2560"},{"name":"Mahyar T. Moghaddam","orcid":"https://orcid.org/0000-0001-5028-7546"}]
---

# Mining Architectural Quality Under Agentic AI Adoption: A Causal Study of Java Repositories

- Canonical: https://oalarsen.com/papers/agentic-ai-architecture/
- Authors: Oliver Aleksander Larsen ([ORCID](https://orcid.org/0009-0003-6944-2560)), Mahyar T. Moghaddam ([ORCID](https://orcid.org/0000-0001-5028-7546))
- Year: 2027
- Venue: Euromicro SEAA 2026
- Status: Published in Springer LNCS (Software Engineering and Advanced Applications), pages 500-516. Presented at Euromicro SEAA 2026 STREAM, Krakow.
- arXiv: https://arxiv.org/abs/2606.13298
- DOI: https://doi.org/10.1007/978-3-032-36587-3_34
- Springer: https://link.springer.com/chapter/10.1007/978-3-032-36587-3_34
- PDF: https://oalarsen.com/papers/agentic-ai-architecture/paper.pdf
- Code: https://github.com/Oliver1703dk/seaa2026-replication-package

## Cite this

Published online by Springer in 2026 as part of the LNCS 2027 proceedings volume; cite with the 2027 LNCS print year.

[BibTeX](https://oalarsen.com/papers/agentic-ai-architecture/citation.bib) · [CSL-JSON](https://oalarsen.com/papers/agentic-ai-architecture/citation.csl.json) · [RIS](https://oalarsen.com/papers/agentic-ai-architecture/citation.ris) · [Markdown](https://oalarsen.com/papers/agentic-ai-architecture/index.md)

Larsen, O. A., & Moghaddam, M. T. (2027). Mining Architectural Quality Under Agentic AI Adoption: A Causal Study of Java Repositories. In Euromicro SEAA 2026 (pp. 500-516). Springer. https://doi.org/10.1007/978-3-032-36587-3_34

```bibtex
@inproceedings{larsen2027mining,
  title     = {Mining Architectural Quality Under Agentic AI
               Adoption: A Causal Study of Java Repositories},
  author    = {Larsen, Oliver Aleksander and
               Moghaddam, Mahyar T.},
  booktitle = {Software Engineering and Advanced Applications},
  series    = {Lecture Notes in Computer Science},
  pages     = {500--516},
  volume    = {16864},
  year      = {2027},
  publisher = {Springer},
  doi       = {10.1007/978-3-032-36587-3_34},
  isbn      = {978-3-032-36587-3},
  eprint    = {2606.13298},
  archiveprefix = {arXiv},
  primaryclass  = {cs.SE},
  note      = {STREAM Track}
}
```

## TL;DR

A causal study of 151 Java repositories showing agentic AI adoption leaves architectural smell counts essentially unchanged while code grows 12.8%; the apparent 6.7% drop in smell density is a denominator effect, not an architectural improvement.

## Keywords

agentic AI, vibe coding, AI coding tools, architectural smells, repository mining, causal inference, difference-in-differences, software architecture

## Key Findings & Evaluation Scope

- The study compared 74 repositories with detectable agentic AI adoption against 77 matched controls.
- The analysis used 1,811 monthly Arcan snapshots across 13 months per repository.
- Smell counts changed by +1.1% while lines of code grew 12.8%. The 6.7% density decline reflects the larger denominator.

## Abstract

AI coding tools are now used by a majority of developers, and agentic use of these tools has popularized the practice colloquially called "vibe coding". Yet causal evidence on their effect on software architecture is scarce. Prior causal work has measured code-level outcomes (complexity, static analysis warnings); whether such degradation propagates to architecture-level outcomes remains unknown. We mine 151 open-source Java repositories, 74 with detectable agentic AI adoption (identified via configuration files and Co-Authored-By commit trailers) and 77 propensity-matched controls, across a 13-month per-repository window yielding 1,811 monthly Arcan snapshots. We estimate the causal effect of adoption on architectural smell density (ASD) with a staggered difference-in-differences design and the Borusyak imputation estimator, applying a causal design recently used for code-level metrics to the architecture level. Total smell counts are essentially unchanged (+1.1%, p=0.82) while lines of code grow +12.8% (p=0.003); the resulting 6.7% ASD decline (p=0.004) is therefore a denominator effect rather than an architectural improvement. Per-type estimates and robustness checks (wild cluster bootstrap, Lee bounds, stale-observation sensitivity) corroborate the pattern; pre-trends are flat (Wald p=0.90), consistent with parallel trends. Density-normalized outcomes can mislead when treatment affects system size: raw counts and explicit decomposition are required for causal mining studies of AI tool adoption. The complete replication package, including the curated 151-repository monthly panel, is publicly available.

## FAQs

### Does AI-assisted coding degrade software architecture?

Across 151 open-source Java repositories, agentic AI adoption left total architectural smell counts essentially unchanged (+1.1%, p=0.82) while lines of code grew 12.8%. The study found no evidence of architecture-level degradation, but no genuine improvement either.

### Why does architectural smell density drop after AI adoption?

The 6.7% decline in architectural smell density is a denominator effect: code grows faster than new smells appear. Density-normalized metrics can mislead when a treatment changes system size, so raw counts and explicit decomposition are required.

### How was the causal effect of AI adoption estimated?

With a staggered difference-in-differences design and the Borusyak imputation estimator over 1,811 monthly Arcan snapshots, comparing 74 repositories with detectable agentic AI adoption against 77 propensity-matched controls, with robustness checks including wild cluster bootstrap and Lee bounds.

## Related Research

- [The Agentic Company OS: Substrate Inversion for Sustained Enterprise Agent Deployment](https://oalarsen.com/papers/agentic-company-os/)
- [RAD-AI: Rethinking Architecture Documentation for AI-Augmented Ecosystems](https://oalarsen.com/papers/rad-ai/)
