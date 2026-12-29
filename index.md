---
layout: homepage
---

## About Me

I am a Ph.D. student in Statistics at the [Pennsylvania State University](https://www.psu.edu), advised by Professors Runze Li and Lingzhou Xue. I received my B.S. in Statistics with a minor in Computer Science from the [University of Science and Technology of China](https://en.ustc.edu.cn/) in 2024. I expect to graduate in May 2028.

I develop statistical methods for evaluating and improving machine learning systems. My recent work studies how to measure changes in LLM performance with limited human labels, how to distinguish improvements from repeated attempts in prompt optimization, and how to learn from a sequence of changing tasks without losing useful historical information.

[Research](#research) · [Publications](#publications) · [Teaching](#teaching) · [Honors](#honors)

## Research

- **Label-efficient LLM evaluation.** Estimating the difference between model versions using paired responses, automated judges, and a small reference-label budget.
- **Evaluating prompt optimization.** Using controlled experiments to separate the effects of prompt edits, reruns, and exposure to particular failures.
- **Continual learning and sparse estimation.** Preserving historical information while adapting to task shifts, with connections to high-dimensional statistics and optimization.

## Publications

### Accepted

**Score-Preserving Continual Lasso under Task Shift**  
**Jingyi Guo**, Runze Li, Lingzhou Xue  
*ICLR 2027 — accepted.* [Paper](https://arxiv.org/abs/2610.32708)

SP-CL preserves the full-history pooled-Lasso solution without revisiting earlier samples. Separating sparsity penalties from the historical state prevents regularization bias from accumulating across tasks.

### Manuscripts under review

**Pair, Freeze, Correct: Auditing Model Updates with Few Reference Labels**  
Zhengtao Gui, **Jingyi Guo** (co-first author), Weining Shen  
*Under review — COLING 2027.*

We pair old and new model responses to the same prompts and use reference labels to correct automated evaluations. Across four math and QA settings, this reduces median estimation RMSE by 30–69% relative to separate stratified audits at the same 200-label budget.

**Is It the Edit or the Rerun? Decomposing Recorded Repairs in Reflective Prompt Optimization**  
Zhengtao Gui, Liner Xiang, **Jingyi Guo**, Weining Shen  
*Under review — NAACL 2027.*

We use reruns, selection controls, and randomized feedback to test what drives recorded repairs. Across four GEPA tasks, reruns alone reproduce at least 45% of the gains attributed to edits on the original failures.

## Teaching

At the Pennsylvania State University:

- **Instructor:** STAT 414, Introduction to Probability Theory — Summer 2025.
- **Teaching Assistant:** STAT 401 — Fall 2025; STAT 200 — Spring 2026; STAT 508 — Summer 2026; STAT 462 — Fall 2026.

## Honors

- **University Graduate Fellowship**, Pennsylvania State University — 2024–2026.
- **First Prize**, Chinese Mathematics Competitions — 2022.
- **Outstanding Student Scholarship**, USTC (top 10%) — 2021 and 2022.
