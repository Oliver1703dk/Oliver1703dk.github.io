---
title: "Hybrid Large-Language-Model Meal Recommender System for Athletes: A Short Communication"
authors: ["Oliver Aleksander Larsen","Vinay Chakravarthi Gogineni"]
venue: "SSRN"
year: 2026
status: "SSRN preprint"
doi: "10.2139/ssrn.6233133"
arxiv: null
canonical: "https://oalarsen.com/papers/meal-recommender/"
bibtex: "https://oalarsen.com/papers/meal-recommender/citation.bib"
csl_json: "https://oalarsen.com/papers/meal-recommender/citation.csl.json"
ris: "https://oalarsen.com/papers/meal-recommender/citation.ris"
keywords: ["LLM","LoRA","PEFT","meal recommendation","sports nutrition","Mistral-7B","in-context learning","recommender system"]
orcids: [{"name":"Oliver Aleksander Larsen","orcid":"https://orcid.org/0009-0003-6944-2560"}]
---

# Hybrid Large-Language-Model Meal Recommender System for Athletes: A Short Communication

- Canonical: https://oalarsen.com/papers/meal-recommender/
- Authors: Oliver Aleksander Larsen ([ORCID](https://orcid.org/0009-0003-6944-2560)), Vinay Chakravarthi Gogineni
- Year: 2026
- Venue: SSRN
- Status: SSRN preprint
- DOI: https://doi.org/10.2139/ssrn.6233133
- SSRN: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6233133
- SSRN identifier: 6233133

## Cite this

[BibTeX](https://oalarsen.com/papers/meal-recommender/citation.bib) · [CSL-JSON](https://oalarsen.com/papers/meal-recommender/citation.csl.json) · [RIS](https://oalarsen.com/papers/meal-recommender/citation.ris) · [Markdown](https://oalarsen.com/papers/meal-recommender/index.md)

Larsen, O. A., & Gogineni, V. C. (2026). Hybrid Large-Language-Model Meal Recommender System for Athletes: A Short Communication [Preprint]. SSRN. https://doi.org/10.2139/ssrn.6233133

```bibtex
@misc{larsen2026mealrec,
  title     = {Hybrid Large-Language-Model Meal Recommender
               System for Athletes: A Short Communication},
  author    = {Larsen, Oliver Aleksander and
               Gogineni, Vinay Chakravarthi},
  year      = {2026},
  howpublished = {SSRN},
  doi       = {10.2139/ssrn.6233133}
}
```

## TL;DR

A hybrid LLM recommender for CarboPlanner that combines in-context learning with LoRA fine-tuned Mistral-7B, achieving 46.7% accuracy and 100% format adherence, outperforming ICL-only and random baselines.

## Keywords

LLM, LoRA, PEFT, meal recommendation, sports nutrition, Mistral-7B, in-context learning, recommender system

## Key Findings & Evaluation Scope

- The system combines in-context learning with LoRA fine-tuning of Mistral-7B-Instruct.
- On 1000 held-out prompts, the hybrid model reached 46.7% accuracy versus 41.5% for in-context learning alone and 20% for random selection.
- Format adherence reached 100% for both the hybrid model and random selection, compared with 39.7% for in-context learning alone.

## Abstract

Athletes often struggle with static, rule-based meal plans that fail to adapt to evolving personal preferences and feedback, leading to reduced adherence and suboptimal nutrition for performance. This short communication introduces a hybrid large-language-model (LLM)-driven recommender system to personalize meal recommendations within CarboPlanner, a sports nutrition platform. The system combines in-context learning (ICL) for short-term adaptation via dynamic prompts incorporating user profiles, recent feedback, and meal candidates, with parameter-efficient fine-tuning (PEFT) using low-rank adaptation (LoRA) on the Mistral-7B-Instruct model for long-term, system-wide learning from accumulated feedback. Implemented as a modular Flask API integrated seamlessly into CarboPlanner's existing infrastructure (Flutter app, NestJS backend, and MongoDB database), the system processes athlete feedback through dual loops: immediate ICL updates and periodic PEFT retraining. Evaluation on 1000 test prompts from a held-out dataset demonstrated superior performance over baselines. The hybrid model achieved 46.7% prediction accuracy and 100% format adherence, outperforming the non-fine-tuned ICL-only model (41.5% accuracy, 39.7% format adherence) and random selection (20% accuracy, 100% format adherence).

## FAQs

### What model does the meal recommender use?

The system uses Mistral-7B-Instruct fine-tuned with LoRA/PEFT (Parameter-Efficient Fine-Tuning), enabling dietary-aware meal generation without full model retraining.

### How accurate is the meal recommender?

The hybrid model achieves 46.7% prediction accuracy and 100% format adherence on 1000 test prompts, outperforming ICL-only (41.5% accuracy, 39.7% format adherence) and random selection (20% accuracy).

### Is this related to CarboPlanner?

This research extends the BSc thesis work at SDU, integrating a hybrid LLM recommender into CarboPlanner's existing sports nutrition platform.

## Related Research

- [SAGAI-MID: A Generative AI-Driven Middleware for Dynamic Runtime Interoperability](https://oalarsen.com/papers/sagai-mid/)
- [Persona-as-Configuration: Generative Stakeholder Reporting for Agricultural Floods](https://oalarsen.com/papers/persona-as-configuration/)
