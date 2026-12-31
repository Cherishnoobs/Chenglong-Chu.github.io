---
permalink: /blog/
title: "Blog"
excerpt: "Technical notes and thoughts on long-sequence modeling, generative recommendation, and multimodal foundation models."
author_profile: true
---

<section class="blog-hero">
  <div class="hero-eyebrow">
    <span class="hero-status">
      <span class="hero-status-dot" aria-hidden="true"></span>
      Cherish's Log · Notes &amp; Essays
    </span>
    <span class="blog-count-pill">{{ site.posts.size }} {% if site.posts.size == 1 %}Post{% else %}Posts{% endif %}</span>
  </div>
  <h1 class="blog-page-title">Blog &amp; Technical Notes</h1>
  <p class="blog-page-desc">
    Informal research notes, engineering reflections, and paper reading summaries on
    <strong>Long-Sequence Modeling (KSA)</strong>, <strong>Generative Recommendation (LLM4Rec)</strong>,
    and <strong>Unified Multimodal Models</strong>.
  </p>

  {% assign all_tags = "" | split: "" %}
  {% for post in site.posts %}
    {% for tag in post.tags %}
      {% unless all_tags contains tag %}
        {% assign all_tags = all_tags | push: tag %}
      {% endunless %}
    {% endfor %}
  {% endfor %}

  {% if all_tags.size > 0 %}
    <div class="blog-tag-filters" role="group" aria-label="Filter posts by tag">
      <button type="button" class="blog-tag-btn is-active" data-blog-tag="all" aria-pressed="true">All</button>
      {% for tag in all_tags %}
        <button type="button" class="blog-tag-btn" data-blog-tag="{{ tag | downcase }}" aria-pressed="false">#{{ tag }}</button>
      {% endfor %}
    </div>
  {% endif %}
</section>

<div class="blog-list">
  {% if site.posts.size > 0 %}
    {% for post in site.posts %}
      {% assign plain_chars = post.content | strip_html | strip_newlines | size %}
      {% assign read_mins = plain_chars | divided_by: 900 | plus: 1 %}
      {% capture tag_attr %}{% for t in post.tags %}{{ t | downcase }} {% endfor %}{% endcapture %}
      <article class="blog-post-card" data-post-tags="{{ tag_attr | strip }}">
        <div class="blog-post-meta">
          <time class="blog-post-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y.%m.%d" }}</time>
          <span class="blog-post-readtime">{{ read_mins }} min read</span>
          {% if post.tags and post.tags.size > 0 %}
            <div class="blog-post-tags">
              {% for tag in post.tags %}
                <span>#{{ tag }}</span>
              {% endfor %}
            </div>
          {% endif %}
        </div>
        <h2 class="blog-post-title">
          <a href="{{ site.baseurl }}{{ post.url }}" target="_self">{{ post.title }}</a>
        </h2>
        <p class="blog-post-excerpt">{{ post.subtitle | default: post.excerpt | strip_html | truncate: 180 }}</p>
        <a class="blog-post-readmore" href="{{ site.baseurl }}{{ post.url }}" target="_self">Read note <i class="fas fa-arrow-right" aria-hidden="true"></i></a>
      </article>
    {% endfor %}
  {% else %}
    <div class="blog-empty-card">
      <div class="blog-empty-icon" aria-hidden="true"><i class="fas fa-feather-alt"></i></div>
      <p class="blog-empty-title">Coming soon</p>
      <p class="blog-empty-sub">Notes on long-sequence modeling, LLM4Rec, and multimodal systems are on the way.</p>
    </div>
  {% endif %}
</div>
