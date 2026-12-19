---
title: "BitSov: A Composable Bitcoin-Native Architecture for Sovereign Internet Infrastructure"
authors: ["Oliver Aleksander Larsen","Rasmus Thorsen Larsen","Mahyar T. Moghaddam"]
venue: "BlockArch 2026 Workshop at IEEE ICSA 2026"
year: 2026
status: "Published"
doi: "10.1109/icsa-c68850.2026.00060"
arxiv: "2603.28727"
canonical: "https://oalarsen.com/papers/bitsov/"
bibtex: "https://oalarsen.com/papers/bitsov/citation.bib"
csl_json: "https://oalarsen.com/papers/bitsov/citation.csl.json"
ris: "https://oalarsen.com/papers/bitsov/citation.ris"
keywords: ["blockchain architecture","Bitcoin","Lightning Network","layered settlement","sovereign infrastructure","payment-gated messaging","decentralized identity"]
orcids: [{"name":"Oliver Aleksander Larsen","orcid":"https://orcid.org/0009-0003-6944-2560"},{"name":"Mahyar T. Moghaddam","orcid":"https://orcid.org/0000-0001-5028-7546"}]
---

# BitSov: A Composable Bitcoin-Native Architecture for Sovereign Internet Infrastructure

- Canonical: https://oalarsen.com/papers/bitsov/
- Authors: Oliver Aleksander Larsen ([ORCID](https://orcid.org/0009-0003-6944-2560)), Rasmus Thorsen Larsen, Mahyar T. Moghaddam ([ORCID](https://orcid.org/0000-0001-5028-7546))
- Year: 2026
- Venue: BlockArch 2026 Workshop at IEEE ICSA 2026
- Status: Published in the 2026 IEEE ICSA Companion (ICSA-C) proceedings on IEEE Xplore
- arXiv: https://arxiv.org/abs/2603.28727
- DOI: https://doi.org/10.1109/icsa-c68850.2026.00060
- IEEE Xplore: https://ieeexplore.ieee.org/document/11641158
- PDF: https://oalarsen.com/papers/bitsov/paper.pdf

## Cite this

[BibTeX](https://oalarsen.com/papers/bitsov/citation.bib) · [CSL-JSON](https://oalarsen.com/papers/bitsov/citation.csl.json) · [RIS](https://oalarsen.com/papers/bitsov/citation.ris) · [Markdown](https://oalarsen.com/papers/bitsov/index.md)

Larsen, O. A., Larsen, R. T., & Moghaddam, M. T. (2026). BitSov: A Composable Bitcoin-Native Architecture for Sovereign Internet Infrastructure. In 2026 IEEE 23rd International Conference on Software Architecture Companion (ICSA-C) (pp. 273-276). IEEE. https://doi.org/10.1109/icsa-c68850.2026.00060

```bibtex
@inproceedings{larsen2026bitsov,
  title     = {BitSov: A Composable Bitcoin-Native Architecture
               for Sovereign Internet Infrastructure},
  author    = {Larsen, Oliver Aleksander and
               Larsen, Rasmus Thorsen and
               Moghaddam, Mahyar T.},
  booktitle = {2026 IEEE 23rd International Conference on Software Architecture Companion (ICSA-C)},
  year      = {2026},
  doi       = {10.1109/icsa-c68850.2026.00060},
  publisher = {IEEE},
  pages     = {273--276},
  eprint    = {2603.28727},
  archiveprefix = {arXiv},
  primaryclass  = {cs.CR}
}
```

## TL;DR

An eight-layer Bitcoin-native protocol stack for sovereign internet infrastructure, featuring payment-gated messaging, timechain-locked contracts, and a self-sustaining economic flywheel.

## Keywords

blockchain architecture, Bitcoin, Lightning Network, layered settlement, sovereign infrastructure, payment-gated messaging, decentralized identity

## Key Findings & Evaluation Scope

- BitSov combines Bitcoin and Lightning with decentralized storage, federated messaging and mesh connectivity.
- The design uses Lightning micropayments for frequent messages and on-chain transactions for auditability.
- The position paper outlines an agenda for empirical validation.

## Abstract

Today's internet concentrates identity, payments, communication, and content hosting under a small number of corporate intermediaries, creating single points of failure, enabling censorship, and extracting economic rent from participants. We present BitSov, an architectural framework for sovereign internet infrastructure that composes existing decentralized technologies (Bitcoin, Lightning Network, decentralized storage, federated messaging, and mesh connectivity) into a unified, eight-layer protocol stack anchored to Bitcoin's base layer. The framework introduces three architectural patterns: (1) payment-gated messaging, where every transmitted message requires cryptographic proof of a Bitcoin payment, deterring spam through economic incentives rather than moderation; (2) timechain-locked contracts, which anchor subscriptions and licenses to Bitcoin block height (the timechain) rather than calendar dates; and (3) a self-sustaining economic flywheel that converts service revenue into infrastructure growth. A dual settlement model supports both on-chain transactions for permanence and auditability and Lightning micropayments for high-frequency messaging. As a position paper, we analyze the quality attributes, discuss open challenges, and propose a research agenda for empirical validation.

## FAQs

### What is Bitcoin-native sovereign infrastructure?

Infrastructure that uses Bitcoin's blockchain and Lightning Network as foundational layers, removing dependence on centralized DNS, CAs, and cloud providers.

### What are the three architectural patterns in BitSov?

Payment-gated messaging (spam prevention via micropayments), timechain-locked contracts (time-bound agreements settled on-chain), and a self-sustaining economic flywheel (network effects that fund infrastructure).

## Related Research

- [NostrAgent: A Decentralized Identity and Delegation Architecture for Sovereign Agentic Systems](https://oalarsen.com/papers/nostr-agent/)
- [The Agentic Company OS: Substrate Inversion for Sustained Enterprise Agent Deployment](https://oalarsen.com/papers/agentic-company-os/)
