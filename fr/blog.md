---
ref: blog
layout: page
title: "Blog"
---

Ce blog rassemble des billets ponctuels sur l’IA, la recherche, l’enseignement  
et quelques projets personnels.

<ul class="post-list">
  {% assign posts_fr = site.posts | where: "lang", "fr" %}
  {% for post in posts_fr %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
