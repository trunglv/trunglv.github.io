---
layout: page
title: "DSPy Advanced: Diving Deeper"
permalink: /courses/dspy-advanced/
---

<nav class="course-crumbs" aria-label="Breadcrumb"><a href="{{ '/courses/' | relative_url }}">Courses</a> <span aria-hidden="true">›</span> DSPy Advanced</nav>

This course follows the "Diving Deeper" part of the [DSPy docs](https://dspy.ai/current/diving-deeper/signatures-in-depth/), with one lesson for each page. Every lesson has a diagram, small code examples, a list of common mistakes and an exercise.

Take the [basic DSPy course]({{ '/courses/dspy/' | relative_url }}) first. The lessons are written for DSPy 3.5. Versions change, so check the docs for exact syntax before you rely on it.

<div class="archive">
  {% assign series_posts = site.posts | where: "series", "dspy-advanced" | sort: "series_order" %}
  {% assign sections = series_posts | group_by: "course_section" %}
  {% for section in sections %}
  <section class="archive-year">
    <h2 class="archive-year-title">{{ section.name }}</h2>
    <ul class="post-list">
      {% for post in section.items %}
      <li class="post-list-item">
        <a href="{{ post.url | relative_url }}">
          <span class="post-list-title">{{ post.title | remove: "DSPy Advanced " }}</span>
        </a>
      </li>
      {% endfor %}
    </ul>
  </section>
  {% endfor %}
</div>
