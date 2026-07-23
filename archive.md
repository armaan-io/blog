---
layout: default
title: Archive
description: A chronological archive of Armaan's writing.
permalink: /archive/
---

<section class="archive" aria-labelledby="archive-title">
  <p class="eyebrow">All writing</p>
  <h1 id="archive-title">Archive</h1>

{% if site.posts.size > 0 %}
<div class="post-list">
{% for post in site.posts %}
{% include post-summary.html post=post %}
{% endfor %}
</div>
{% else %}
<p class="empty-state">There are no published posts yet.</p>
{% endif %}
</section>
