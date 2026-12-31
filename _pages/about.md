---
permalink: /
title: ""
excerpt: "Chenglong Chu (储成龙) · Engineer @ Kwai OneRec Team · Generative Recommendation, Long-Sequence Modeling (KSA), and Unified Multimodal Models (Keye-VL / Kelix)"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% assign gs = site.data.scholar %}

<span class="anchor" id="about-me"></span>

<section class="profile-hero" aria-label="Introduction and academic impact">
  <div class="hero-eyebrow">
    <span class="hero-status">
      <span class="hero-status-dot" aria-hidden="true"></span>
      Kuaishou · OneRec Team · Beijing
    </span>
    <div class="hero-quick-links">
      <a class="hero-jump" href="#publications" target="_self">Publications <i class="fas fa-arrow-down" aria-hidden="true"></i></a>
      <a class="hero-jump is-secondary" href="{{ site.baseurl }}/blog/" target="_self">Blog <i class="fas fa-arrow-right" aria-hidden="true"></i></a>
    </div>
  </div>

  <p class="hero-lead">
    Hi, I am <strong>Chenglong Chu (储成龙)</strong>, an <strong>Engineer</strong> at
    <a href="https://www.kuaishou.com/en" rel="noopener noreferrer">Kuaishou</a> working with the
    <strong>OneRec Team</strong> on next-generation generative recommendation systems and efficient long-sequence foundation models.
  </p>
  <p class="hero-body">
    I received my M.S. from <a href="https://en.dlut.edu.cn/" rel="noopener noreferrer">Dalian University of Technology</a>,
    advised by <a href="http://ubinec.org/zfm/cn/index.html" rel="noopener noreferrer">Prof. Fangming Zhong</a>.
    My research focuses on <strong>Generative Recommendation (LLM4Rec)</strong>,
    <strong>Long-Sequence Modeling</strong>, and <strong>Unified Multimodal Models (LLM / VLM)</strong> —
    including first-author work on <strong>Kwai Summary Attention (KSA, EMNLP 2026 Findings)</strong> and
    <strong>KSA V2</strong>, alongside core contributions to the <strong>OneRec / OneReason</strong>,
    <strong>Keye-VL</strong>, and <strong>Kelix</strong> series.
  </p>

  <div class="scholar-showcase">
    <div class="scholar-metrics" aria-label="Google Scholar metrics">
      <a class="scholar-metric-card is-accent" href="{{ gs.profile_url }}" rel="noopener noreferrer">
        <span class="scholar-metric-value" id="total_cit">{{ gs.citedby }}</span>
        <span class="scholar-metric-label">Citations</span>
      </a>
      <a class="scholar-metric-card" href="{{ gs.profile_url }}" rel="noopener noreferrer">
        <span class="scholar-metric-value" id="h_index">{{ gs.h_index }}</span>
        <span class="scholar-metric-label">h-index</span>
      </a>
      <a class="scholar-metric-card" href="{{ gs.profile_url }}" rel="noopener noreferrer">
        <span class="scholar-metric-value" id="i10_index">{{ gs.i10_index }}</span>
        <span class="scholar-metric-label">i10-index</span>
      </a>
      <a class="scholar-metric-card" href="#publications" target="_self">
        <span class="scholar-metric-value">{{ gs.total_publications }}</span>
        <span class="scholar-metric-label">Selected Works</span>
      </a>
    </div>

    <a class="citation-growth" href="{{ gs.profile_url }}" rel="noopener noreferrer" aria-label="Google Scholar annual citations growth">
      <div class="citation-growth-header">
        <span class="citation-growth-title"><i class="fas fa-chart-bar" aria-hidden="true"></i> Citations / Year</span>
        <span class="citation-growth-sub">Google Scholar · {{ gs.updated }}</span>
      </div>
      <div class="citation-bars">
        {% for row in gs.yearly_citations %}
        <div class="citation-bar-row">
          <span class="citation-bar-year">{{ row.year }}</span>
          <span class="citation-bar-track"><span class="citation-bar-fill" style="width: {{ row.pct }}%;"></span></span>
          <span class="citation-bar-count">{{ row.count }}</span>
        </div>
        {% endfor %}
      </div>
    </a>
  </div>

  <div class="profile-tags" aria-label="Research interests">
    <span>Generative Rec (LLM4Rec)</span>
    <span>Long-Sequence Modeling (KSA)</span>
    <span>Unified LLM / VLM</span>
    <span>OneRec / OneReason</span>
    <span>Keye-VL</span>
    <span>Kelix</span>
  </div>
</section>

<span class="anchor" id="news"></span>
<h2 class="section-heading">
  <span class="section-icon icon-news" aria-hidden="true"><i class="fas fa-bolt"></i></span>
  <span class="section-title">News</span>
  <span class="section-subtitle">Recent Highlights</span>
</h2>

<div class="news-card">
  <ul class="news-list">
    <li class="news-item is-recent">
      <span class="news-dot" aria-hidden="true"></span>
      <span class="news-date">2026.10</span>
      <span class="news-text">Released <a href="https://arxiv.org/abs/2610.18654" rel="noopener noreferrer">Kwai Summary Attention V2</a> (C-KSA &amp; S-KSA), cutting resident 128K KV cache by 40.4% with 1.51× prefill speedup, along with open-source <a href="https://github.com/Kuaishou-OneRec/KSA" rel="noopener noreferrer">code</a> and <a href="https://huggingface.co/collections/OpenOneRec/KSA" rel="noopener noreferrer">checkpoints</a>.</span>
    </li>
    <li class="news-item is-recent">
      <span class="news-dot" aria-hidden="true"></span>
      <span class="news-date">2026.10</span>
      <span class="news-text">First-author paper <a href="https://aclanthology.org/2026.findings-emnlp.1953/" rel="noopener noreferrer"><strong>Kwai Summary Attention (KSA)</strong></a> was published in <strong>Findings of EMNLP 2026</strong>.</span>
    </li>
    <li class="news-item">
      <span class="news-dot" aria-hidden="true"></span>
      <span class="news-date">2026.09</span>
      <span class="news-text">Released the <a href="https://arxiv.org/abs/2609.39828" rel="noopener noreferrer">KUAISHOU Explorer LLM-Rec Challenge 2026</a> technical report with the SIGIR 2026 community.</span>
    </li>
    <li class="news-item">
      <span class="news-dot" aria-hidden="true"></span>
      <span class="news-date">2026.06</span>
      <span class="news-text">Released <a href="https://arxiv.org/abs/2606.06260" rel="noopener noreferrer">OneReason Technical Report</a> and open-sourced the <a href="https://huggingface.co/OpenOneRec/OneReason-0.8B-pretrain-competition" rel="noopener noreferrer">OneReason-0.8B Pretrain checkpoint</a>.</span>
    </li>
    <li class="news-item">
      <span class="news-dot" aria-hidden="true"></span>
      <span class="news-date">2026.02</span>
      <span class="news-text">Released <a href="https://arxiv.org/abs/2602.09843" rel="noopener noreferrer">Kelix Technical Report</a> on discrete vision tokenization for unified multimodal understanding and generation.</span>
    </li>
    <li class="news-item is-extra">
      <span class="news-dot" aria-hidden="true"></span>
      <span class="news-date">2024.12</span>
      <span class="news-text">Joined the <strong>Kuaishou OneRec Team</strong> as an Engineer, working on industrial generative recommendation, long-sequence modeling, and unified multimodal models (<strong>OneRec</strong>, <strong>Keye-VL</strong>, <strong>Kelix</strong>).</span>
    </li>
    <li class="news-item is-extra">
      <span class="news-dot" aria-hidden="true"></span>
      <span class="news-date">2024</span>
      <span class="news-text">Graduated with an M.S. from Dalian University of Technology, advised by Prof. Fangming Zhong.</span>
    </li>
  </ul>
  <button type="button" class="news-toggle-btn" id="news-toggle" aria-expanded="false">
    <span class="news-toggle-label">Show earlier news (2)</span>
    <i class="fas fa-chevron-down" aria-hidden="true"></i>
  </button>
</div>

<span class="anchor" id="education"></span>
<h2 class="section-heading">
  <span class="section-icon icon-edu" aria-hidden="true"><i class="fas fa-graduation-cap"></i></span>
  <span class="section-title">Education</span>
</h2>

<div class="timeline-card">
  <div class="timeline-logo">
    <img src="{{ site.baseurl }}/images/logos/dlut.png" alt="Dalian University of Technology">
  </div>
  <div class="timeline-body">
    <div class="card-header-row">
      <div>
        <div class="timeline-title">Dalian University of Technology</div>
        <div class="timeline-meta">M.S. · School of Software Technology · Dalian</div>
      </div>
      <span class="date-pill">Graduated</span>
    </div>
    <p>Advised by <a href="http://ubinec.org/zfm/cn/index.html" rel="noopener noreferrer">Prof. Fangming Zhong</a>.
    Research focused on cross-modal representation learning.</p>
  </div>
</div>

<span class="anchor" id="work-experiences"></span>
<h2 class="section-heading">
  <span class="section-icon icon-work" aria-hidden="true"><i class="fas fa-briefcase"></i></span>
  <span class="section-title">Work Experiences</span>
</h2>

<div class="experience-grid">
  <div class="experience-card highlight">
    <div class="company-logo">
      <img src="{{ site.baseurl }}/images/logos/kuaishou.svg" alt="Kuaishou">
    </div>
    <div class="experience-content">
      <div class="experience-header">
        <div>
          <div class="experience-company">Kuaishou · OneRec Team</div>
          <div class="experience-role">Engineer · Beijing</div>
        </div>
        <div class="experience-date-group">
          <span class="status-pill-current">Current</span>
          <span class="date-pill">2024.12 – Present</span>
        </div>
      </div>
      <ul>
        <li>Lead research on efficient long-sequence modeling — designing <strong>Kwai Summary Attention (KSA, EMNLP 2026 Findings)</strong> and <strong>KSA V2</strong> (C-KSA / S-KSA) for scalable KV-cache compression and sparse long-context prefilling.</li>
        <li>Build and scale the <strong>OneRec / OpenOneRec</strong> generative recommendation foundation models for industrial deployment and open benchmarks.</li>
        <li>Contribute to <strong>OneReason</strong> and the <strong>KUAISHOU Explorer LLM-Rec Challenge 2026</strong>, advancing reasoning-driven generative recommendation and open model releases.</li>
        <li>Contribute to unified multimodal understanding and generation models, including the <strong>Keye-VL</strong> series and <strong>Kelix</strong>.</li>
      </ul>
    </div>
  </div>

  <div class="experience-card">
    <div class="company-logo">
      <img src="{{ site.baseurl }}/images/logos/meituan.jpg" alt="Meituan">
    </div>
    <div class="experience-content">
      <div class="experience-header">
        <div>
          <div class="experience-company">Meituan · LongCat</div>
          <div class="experience-role">Research Intern · Beijing</div>
        </div>
        <span class="date-pill">2024.05 – 2024.08</span>
      </div>
      <ul>
        <li>Worked on large language model research and engineering within the LongCat team.</li>
        <li>Contributed to model training, evaluation pipelines, and downstream applications.</li>
      </ul>
    </div>
  </div>
</div>

<span class="anchor" id="publications"></span>
<h2 class="section-heading">
  <span class="section-icon icon-pub" aria-hidden="true"><i class="fas fa-book-open"></i></span>
  <span class="section-title">Publications</span>
  <span class="section-subtitle">{{ gs.total_publications }} Selected Papers &amp; Technical Reports</span>
</h2>

<div class="pub-toolbar">
  <div class="pub-filters" role="group" aria-label="Filter publications">
    <button type="button" class="pub-filter-btn is-active" data-filter="all" aria-pressed="true">All <span class="filter-count">10</span></button>
    <button type="button" class="pub-filter-btn" data-filter="tech-report" aria-pressed="false">Technical Reports <span class="filter-count">9</span></button>
    <button type="button" class="pub-filter-btn" data-filter="peer-reviewed" aria-pressed="false">Conferences <span class="filter-count">2</span></button>
    <button type="button" class="pub-filter-btn" data-filter="first-author" aria-pressed="false">First Author <span class="filter-count">1</span></button>
  </div>
  <div class="pub-scholar-note">
    Synced with <a href="{{ gs.profile_url }}" rel="noopener noreferrer">Google Scholar</a> ({{ gs.updated }})
  </div>
</div>

<div class="publication-list">
  {% assign p = gs.publications.ksa_v2 %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2026.10</span>
      </div>
      <span class="pub-citation-pill show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2610.18654" rel="noopener noreferrer">Kwai Summary Attention V2 Technical Report</a>
    </div>
    <p class="pub-authors">OneRec Team, <strong>Chenglong Chu</strong>, Guohong Mu, Guowang Zhang, Hao Peng, Hui Wang, et al.</p>
    <p class="pub-summary">Introduces <strong>Compressed KSA (C-KSA)</strong> and <strong>Sparse KSA (S-KSA)</strong>, using summary tokens as both compressed KV memory and block-level sparse indexers; reduces resident KV cache by <strong>40.4%</strong> at 128K context with <strong>1.51× prefill</strong> and <strong>1.27× decode</strong> throughput gains.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2610.18654" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <a href="https://github.com/Kuaishou-OneRec/KSA" rel="noopener noreferrer" data-gh-repo="Kuaishou-OneRec/KSA"><i class="fab fa-github" aria-hidden="true"></i> Code<span class="gh-star-badge"><i class="fas fa-star" aria-hidden="true"></i> {{ gs.github_stars.ksa }}</span></a>
      <a href="https://huggingface.co/collections/OpenOneRec/KSA" rel="noopener noreferrer"><i class="fas fa-cube" aria-hidden="true"></i> Models</a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="ksa_v2" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.ksa_v1 %}
  <div class="publication-item featured" data-category="tech-report peer-reviewed first-author">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2026.04</span>
        <span class="pub-role-badge"><i class="fas fa-star" aria-hidden="true"></i> First Author</span>
      </div>
      <span class="pub-citation-pill show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2604.24432" rel="noopener noreferrer">Kwai Summary Attention Technical Report (KSA)</a>
    </div>
    <p class="pub-authors"><strong>Chenglong Chu</strong>, Hao Peng, Hui Wang, Jiangxia Cao, Lu Ren, Zhiyuan Liang, Ziqi Wang, Hongtao Cheng, Yi Su, Xinchen Luo, Jian Liang, Ruiming Tang, Guorui Zhou, Han Li</p>
    <div class="pub-accepted-banner">
      <i class="fas fa-award" aria-hidden="true"></i>
      <span>Accepted to <strong>Findings of EMNLP 2026</strong> (pp. 41635–41655)</span>
      <a href="https://aclanthology.org/2026.findings-emnlp.1953/" rel="noopener noreferrer">ACL Anthology ↗</a>
    </div>
    <p class="pub-summary">Periodic learnable summary tokens with chunk-level attention for O(n/k) long-sequence compression; orthogonal to GQA and MLA with up to <strong>8× KV-cache compression</strong>, while Hybrid-KSA outperforms Hybrid-GDN by <strong>+5.48%</strong> on RULER-128K.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2604.24432" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <a href="https://github.com/Kuaishou-OneRec/KSA" rel="noopener noreferrer" data-gh-repo="Kuaishou-OneRec/KSA"><i class="fab fa-github" aria-hidden="true"></i> Code<span class="gh-star-badge"><i class="fas fa-star" aria-hidden="true"></i> {{ gs.github_stars.ksa }}</span></a>
      <a href="https://huggingface.co/collections/OpenOneRec/KSA" rel="noopener noreferrer"><i class="fas fa-cube" aria-hidden="true"></i> Models</a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="ksa_v1" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.llmrec_challenge26 %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2026.09</span>
      </div>
      <span class="pub-citation-pill show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2609.39828" rel="noopener noreferrer">KUAISHOU Explorer LLM-Rec Challenge 2026: Reasoning Generative Recommendation</a>
    </div>
    <p class="pub-authors">Jiangxia Cao, Hao Peng, Wenlong Xu, ..., <strong>Chenglong Chu</strong>, et al.</p>
    <p class="pub-summary">Overview, datasets, and winning solutions for the Kuaishou Explorer LLM-Rec Challenge (co-organized with the SIGIR 2026 community), advancing reasoning-enhanced generative recommendation built upon OneRec, OpenOneRec, and OneReason.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2609.39828" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <a href="https://huggingface.co/OpenOneRec" rel="noopener noreferrer"><i class="fas fa-cube" aria-hidden="true"></i> Models &amp; Data</a>
      <a href="https://github.com/Kuaishou-OneRec/OpenOneRec" rel="noopener noreferrer" data-gh-repo="Kuaishou-OneRec/OpenOneRec"><i class="fab fa-github" aria-hidden="true"></i> Code<span class="gh-star-badge"><i class="fas fa-star" aria-hidden="true"></i> {{ gs.github_stars.openonerec }}</span></a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="llmrec_challenge26" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.onereason %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2026.06</span>
      </div>
      <span class="pub-citation-pill show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2606.06260" rel="noopener noreferrer">OneReason Technical Report</a>
    </div>
    <p class="pub-authors">OneRec Team, <strong>Chenglong Chu</strong>, et al.</p>
    <p class="pub-summary">Reasoning foundation models for generative recommendation, connecting LLMs with itemic-token-based recommender systems through perception pre-training, cognition-enhanced CoT SFT, and specialize-then-unify RL.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2606.06260" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <a href="https://huggingface.co/OpenOneRec/OneReason-0.8B-pretrain-competition" rel="noopener noreferrer"><i class="fas fa-cube" aria-hidden="true"></i> Model</a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="onereason" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.kelix %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2026.02</span>
      </div>
      <span class="pub-citation-pill show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2602.09843" rel="noopener noreferrer">Kelix Technical Report: Closing the Understanding Gap of Discrete Tokens in Unified Multimodal Models</a>
    </div>
    <p class="pub-authors">Kuaishou Technology, <strong>Chenglong Chu</strong>, et al.</p>
    <p class="pub-summary">Product-quantization-based discrete vision tokenization for unified understanding &amp; generation. Fully discrete autoregressive design achieving <strong>OCRBench 86.7</strong> (surpassing prior discrete baselines by 23%).</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2602.09843" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="kelix" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.openonerec %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2025.12</span>
      </div>
      <span class="pub-citation-pill is-high-impact show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2512.24762" rel="noopener noreferrer">OpenOneRec Technical Report: An Open Foundation Model and Benchmark to Accelerate Generative Recommendation</a>
    </div>
    <p class="pub-authors">OneRec Team, <strong>Chenglong Chu</strong>, et al.</p>
    <p class="pub-summary">Open foundation models (1.7B / 8B) and <strong>RecIF-Bench</strong> (8 tasks) for generative recommendation, delivering a <strong>+26.8%</strong> Recall@10 improvement on the Amazon benchmark.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2512.24762" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <a href="https://huggingface.co/OpenOneRec" rel="noopener noreferrer"><i class="fas fa-cube" aria-hidden="true"></i> Models</a>
      <a href="https://github.com/Kuaishou-OneRec/OpenOneRec" rel="noopener noreferrer" data-gh-repo="Kuaishou-OneRec/OpenOneRec"><i class="fab fa-github" aria-hidden="true"></i> Code<span class="gh-star-badge"><i class="fas fa-star" aria-hidden="true"></i> {{ gs.github_stars.openonerec }}</span></a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="openonerec" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.keye_vl_1_5 %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2025.09</span>
      </div>
      <span class="pub-citation-pill is-high-impact show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2509.01563" rel="noopener noreferrer">Kwai Keye-VL 1.5 Technical Report</a>
    </div>
    <p class="pub-authors">Keye Team, <strong>Chenglong Chu</strong>, et al.</p>
    <p class="pub-summary">Slow-Fast video encoding with 4-stage progressive pre-training and context extension from 8K to 128K for long-form video understanding.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2509.01563" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <a href="https://kwai-keye.github.io/" rel="noopener noreferrer"><i class="fas fa-globe" aria-hidden="true"></i> Project</a>
      <a href="https://github.com/Kwai-Keye/Keye" rel="noopener noreferrer" data-gh-repo="Kwai-Keye/Keye"><i class="fab fa-github" aria-hidden="true"></i> Code<span class="gh-star-badge"><i class="fas fa-star" aria-hidden="true"></i> {{ gs.github_stars.keye }}</span></a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="keye_vl_1_5" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.onerec_v2 %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2025.08</span>
      </div>
      <span class="pub-citation-pill is-high-impact show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2508.20900" rel="noopener noreferrer">OneRec-V2 Technical Report</a>
    </div>
    <p class="pub-authors">OneRec Team, <strong>Chenglong Chu</strong>, et al.</p>
    <p class="pub-summary">Lazy Decoder-Only architecture (94% fewer FLOPs, scaling to <strong>8B</strong>) plus preference alignment with real-world user interactions. Deployed on Kuaishou / Kuaishou Lite with App Stay Time gains of <strong>+0.467% / +0.741%</strong>.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2508.20900" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="onerec_v2" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.keye_vl %}
  <div class="publication-item" data-category="tech-report">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-tech">arXiv 2025.07</span>
      </div>
      <span class="pub-citation-pill is-high-impact show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://arxiv.org/abs/2507.01949" rel="noopener noreferrer">Kwai Keye-VL Technical Report</a>
    </div>
    <p class="pub-authors">Keye Team, <strong>Chenglong Chu</strong>, et al.</p>
    <p class="pub-summary">8B multimodal foundation model of the Keye-VL series, engineered for short-video and general vision-language understanding.</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2507.01949" rel="noopener noreferrer"><i class="fas fa-scroll" aria-hidden="true"></i> Tech Report</a>
      <a href="https://kwai-keye.github.io/" rel="noopener noreferrer"><i class="fas fa-globe" aria-hidden="true"></i> Project</a>
      <a href="https://github.com/Kwai-Keye/Keye" rel="noopener noreferrer" data-gh-repo="Kwai-Keye/Keye"><i class="fab fa-github" aria-hidden="true"></i> Code<span class="gh-star-badge"><i class="fas fa-star" aria-hidden="true"></i> {{ gs.github_stars.keye }}</span></a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="keye_vl" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>

  {% assign p = gs.publications.hghash_mm23 %}
  <div class="publication-item" data-category="peer-reviewed">
    <div class="pub-header">
      <div class="pub-badges">
        <span class="pub-badge venue-conf">ACM MM 2023</span>
      </div>
      <span class="pub-citation-pill show_paper_citations{% if p.citations == 0 %} is-hidden{% endif %}" data-paper-ids="{{ p.ids }}" data-citations="{{ p.citations }}">{{ p.citations }} citations</span>
    </div>
    <div class="pub-title">
      <a href="https://dl.acm.org/doi/abs/10.1145/3581783.3612116" rel="noopener noreferrer">Hypergraph-Enhanced Hashing for Unsupervised Cross-Modal Retrieval via Robust Similarity Guidance</a>
    </div>
    <p class="pub-authors">Fangming Zhong, <strong>Chenglong Chu</strong>, Zijie Zhu, Zhikui Chen</p>
    <p class="pub-venue-detail">Proceedings of the 31st ACM International Conference on Multimedia (ACM MM '23), pp. 3517–3527</p>
    <p class="pub-summary">Proposes a deep hashing framework with hypergraph-enhanced representation learning and robust similarity guidance to capture high-order semantic structure for unsupervised image-text retrieval.</p>
    <div class="pub-links">
      <a href="https://dl.acm.org/doi/abs/10.1145/3581783.3612116" rel="noopener noreferrer"><i class="fas fa-file-alt" aria-hidden="true"></i> ACM DL</a>
      <button type="button" class="pub-bibtex-btn" data-bibtex-key="hghash_mm23" aria-expanded="false"><i class="fas fa-quote-right" aria-hidden="true"></i> BibTeX</button>
    </div>
  </div>
</div>

{% if site.posts.size > 0 %}
<span class="anchor" id="blog-preview"></span>
<h2 class="section-heading">
  <span class="section-icon icon-blog" aria-hidden="true"><i class="fas fa-feather-alt"></i></span>
  <span class="section-title">Latest Notes</span>
  <a class="section-more-link" href="{{ site.baseurl }}/blog/" target="_self">All posts <i class="fas fa-arrow-right" aria-hidden="true"></i></a>
</h2>

<div class="recent-posts-card">
  {% for post in site.posts limit:3 %}
    <a class="recent-post-row" href="{{ site.baseurl }}{{ post.url }}" target="_self">
      <span class="recent-post-date">{{ post.date | date: "%Y.%m.%d" }}</span>
      <span class="recent-post-main">
        <span class="recent-post-title">{{ post.title }}</span>
        {% if post.subtitle %}
          <span class="recent-post-sub">{{ post.subtitle }}</span>
        {% endif %}
      </span>
      <span class="recent-post-arrow" aria-hidden="true">→</span>
    </a>
  {% endfor %}
</div>
{% endif %}

<span class="anchor" id="contact"></span>
<h2 class="section-heading">
  <span class="section-icon icon-contact" aria-hidden="true"><i class="fas fa-paper-plane"></i></span>
  <span class="section-title">Contact</span>
</h2>

<div class="contact-grid">
  <a class="contact-card" href="mailto:cherish1357785883@gmail.com" target="_self">
    <span class="contact-icon chip-email"><i class="fas fa-envelope" aria-hidden="true"></i></span>
    <span class="contact-meta">
      <span class="contact-label">Email</span>
      <span class="contact-value">cherish1357785883@gmail.com</span>
    </span>
    <span class="contact-arrow" aria-hidden="true">↗</span>
  </a>
  <a class="contact-card" href="https://github.com/Cherishnoobs" rel="noopener noreferrer">
    <span class="contact-icon chip-github"><i class="fab fa-github" aria-hidden="true"></i></span>
    <span class="contact-meta">
      <span class="contact-label">GitHub</span>
      <span class="contact-value">@Cherishnoobs</span>
    </span>
    <span class="contact-arrow" aria-hidden="true">↗</span>
  </a>
  <a class="contact-card" href="{{ gs.profile_url }}" rel="noopener noreferrer">
    <span class="contact-icon chip-scholar"><i class="fas fa-graduation-cap" aria-hidden="true"></i></span>
    <span class="contact-meta">
      <span class="contact-label">Google Scholar</span>
      <span class="contact-value">Chenglong Chu</span>
    </span>
    <span class="contact-arrow" aria-hidden="true">↗</span>
  </a>
  <a class="contact-card" href="https://dblp.org/pid/226/5297" rel="noopener noreferrer">
    <span class="contact-icon chip-dblp"><i class="ai ai-dblp" aria-hidden="true"></i></span>
    <span class="contact-meta">
      <span class="contact-label">DBLP</span>
      <span class="contact-value">dblp.org/pid/226/5297</span>
    </span>
    <span class="contact-arrow" aria-hidden="true">↗</span>
  </a>
</div>

<footer class="site-end-footer">
  <span>Last updated: {{ gs.updated }} · Synced with Google Scholar</span>
  <a class="back-to-top" href="#about-me" target="_self">Back to top <i class="fas fa-arrow-up" aria-hidden="true"></i></a>
</footer>
