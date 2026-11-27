---
ref: blog
layout: page
title: "Blog"
---

This blog hosts occasional posts about AI, research, teaching, and side projects.

<ul class="post-list">
  {% assign posts_en = site.posts | where: "lang", "en" %}
  {% for post in posts_en %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
