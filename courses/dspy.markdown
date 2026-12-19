---
layout: page
title: "DSPy: Program, Don't Prompt"
permalink: /courses/dspy/
---

<nav class="course-crumbs" aria-label="Breadcrumb"><a href="{{ '/courses/' | relative_url }}">Courses</a> <span aria-hidden="true">›</span> DSPy</nav>

This is a short course on [DSPy](https://dspy.ai/current/), the Python framework from Stanford NLP for building AI systems. You declare what a task is, pick a strategy to run it, and let an optimizer tune the prompts against a metric. There are five lessons, and each ends with an exercise.

The course is built from the official docs. Versions change, so check the docs for exact syntax before you rely on it.

<div class="archive">
  {% assign series_posts = site.posts | where: "series", "dspy" | sort: "series_order" %}
  <section class="archive-year">
    <ul class="post-list">
      {% for post in series_posts %}
      <li class="post-list-item">
        <a href="{{ post.url | relative_url }}">
          <span class="post-list-title">{{ post.title }}</span>
        </a>
      </li>
      {% endfor %}
    </ul>
  </section>
</div>
