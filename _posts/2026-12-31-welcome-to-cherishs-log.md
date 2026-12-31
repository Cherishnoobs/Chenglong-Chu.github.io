---
title: "Hello, Cherish's Log"
subtitle: "Why I'm turning my homepage into a lightweight research log for long-sequence modeling, LLM4Rec, and multimodal systems."
date: 2026-12-31 12:00:00 +0800
tags:
  - Long-Context
  - LLM4Rec
  - Notes
math: true
---

Welcome to **Cherish's Log** — a lightweight space where I plan to write informal research notes, engineering takeaways, and reading summaries alongside my homepage.

## What I Plan to Write About

Most of my day-to-day work at the **Kuaishou OneRec Team** revolves around three intersecting problems:

1. **Efficient Long-Sequence Modeling** — designing architectures like **Kwai Summary Attention (KSA / KSA V2)** that compress distant context into periodic summary tokens (reducing sequence-level attention complexity toward $\mathcal{O}(n / k)$ and cutting 128K resident KV cache while staying orthogonal to GQA/MLA).
2. **Generative Recommendation & Reasoning (LLM4Rec)** — connecting large language models with itemic tokens and real-world user feedback across the **OneRec**, **OpenOneRec**, and **OneReason** series.
3. **Unified Multimodal Models** — exploring vision-language understanding and discrete visual tokenization (**Keye-VL**, **Kelix**).

> Good technical reports summarize the final numbers; good blog notes capture the intuitions, dead ends, and system trade-offs that actually led there.

## Quick Authoring Template

Publishing a new note on this site only requires dropping a Markdown file into `_posts/` named `YYYY-MM-DD-your-slug.md`:

```yaml
---
title: "Your Article Title"
subtitle: "One-sentence takeaway shown on the card and article header."
date: 2026-12-31 12:00:00 +0800
tags:
  - Long-Context
  - LLM4Rec
math: true   # enables KaTeX LaTeX rendering for this post only
---
```

Inline math like $\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$ and display equations render automatically when `math: true` is set:

$$
\text{KV Memory}_{\text{KSA}} = \mathcal{O}\!\left(\frac{n}{k} \cdot d\right) \quad \text{with } k\text{-token chunk summary compression}
$$

More deep-dive posts coming soon.
