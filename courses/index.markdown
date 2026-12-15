---
layout: page
title: Courses
permalink: /courses/
---

Each course is a set of study notes in order. Pick a course to see its articles.

<div class="archive">
  <section class="archive-year">
    <ul class="post-list">
      {% for course in site.data.courses %}
      {% assign lessons = site.posts | where: "series", course.id %}
      <li class="post-list-item">
        <a href="{{ course.url | relative_url }}">
          <span class="post-list-title">{{ course.title }} ({{ course.code }})</span>
          <span class="post-list-date">{{ lessons.size }} articles</span>
        </a>
      </li>
      {% endfor %}
    </ul>
  </section>
</div>
