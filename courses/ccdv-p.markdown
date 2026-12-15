---
layout: page
title: "Claude Certified Developer (Professional)"
permalink: /courses/ccdv-p/
---

<nav class="course-crumbs" aria-label="Breadcrumb"><a href="{{ '/courses/' | relative_url }}">Courses</a> <span aria-hidden="true">›</span> CCDV-P</nav>

This course is a set of tutor-style study notes for the Claude Certified Developer (Professional) exam, code CCDV-P. There is one article per sub-skill. Each article has diagrams for the ideas that are easier to see than to read, and a drill at the end so that you can test yourself.

The notes are built from course material. Limits and versions change, so each article explains what a limit does and where it is enforced.

<div class="archive">
  {% assign series_posts = site.posts | where: "series", "ccdv-p" | sort: "series_order" %}
  {% assign sections = series_posts | group_by: "course_section" %}
  {% for section in sections %}
  <section class="archive-year">
    <h2 class="archive-year-title">{{ section.name }}</h2>
    <ul class="post-list">
      {% for post in section.items %}
      <li class="post-list-item">
        <a href="{{ post.url | relative_url }}">
          <span class="post-list-title">{{ post.title | remove: "CCDV-P " }}</span>
        </a>
      </li>
      {% endfor %}
    </ul>
  </section>
  {% endfor %}
</div>
