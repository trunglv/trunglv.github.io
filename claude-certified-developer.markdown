---
layout: page
title: "Claude Certified Developer (Professional)"
permalink: /claude-certified-developer/
---

This series is a set of tutor-style study notes for the Claude Certified Developer (Professional) exam, code CCDV-P. There is one article per sub-skill. Each article has diagrams for the ideas that are easier to see than to read, and a drill at the end so that you can test yourself.

The notes are built from course material. Limits and versions change, so each article explains what a limit does and where it is enforced.

<div class="archive">
  {% assign series_posts = site.posts | where: "series", "ccdv-p" | sort: "series_order" %}
  <section class="archive-year">
    <ul class="post-list">
      {% for post in series_posts %}
      <li class="post-list-item">
        <a href="{{ post.url | relative_url }}">
          <span class="post-list-title">{{ post.title }}</span>
          <time class="post-list-date" datetime="{{ post.date | date_to_xmlschema }}">
            {{ post.date | date: "%b %-d, %Y" }}
          </time>
        </a>
      </li>
      {% endfor %}
    </ul>
  </section>
</div>
