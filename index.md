---
layout: default
---

<div class="hero">
  <h1>Notes on Mechanistic Biology</h1>
  <p>First-principles breakdowns of biochemistry, cell biology, and molecular mechanisms—paired with original scientific illustrations.</p>
</div>

<div class="section-label">Latest Articles</div>

{% for post in site.posts %}
<div class="post-card">
  <div class="post-meta">
    {{ post.date | date: "%B %-d, %Y" }}{% if post.tag %} · {{ post.tag }}{% endif %}
  </div>
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  {% if post.subtitle %}
    <p class="post-subtitle">{{ post.subtitle }}</p>
  {% endif %}
</div>
{% endfor %}
