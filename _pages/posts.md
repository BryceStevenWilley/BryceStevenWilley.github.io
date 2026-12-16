---
layout: page
title: Blogs 
front-page: true 
permalink: /blogs/
---
  {% assign date_format = site.date_format | default: "%Y %b %-d" %}
<h2>All posts</h2>
<p>Posts with the 🌟 are what I'd consider my professional output, throughly researched and edited.</p>
<ul class="post-list">
  {% for post in site.posts %}
  <li>
    {% if post.tags contains 'polished' %}
    🌟
    {% else %}
     
    {% endif %}
    <a class="post-link" href="{{ post.url | relative_url }}">
    {{post.title | escape }}</a>
    <span class="post-meta">({{ post.date | date: date_format }})</span>
  </li>
  {% endfor %}
</ul>

<h2>Update posts</h2>
<p>Do you care about my personal life? These are for you I guess!</p>
<p>These are mostly just saved versions of my <a href="/now/">now page</a>, because it's easier than going through my GitHub history to see them.
  {% assign sketch_date_format = site.date_format | default: "%Y %b" %}
  {% assign unpolished = site.posts | where_exp: "item", "item.tags contains 'update'" %}
<ul>
  {% for post in unpolished %}
  <li>
    <a class="post-link" href="{{ post.url | relative_url }}">{{post.title | escape }}</a>
    <span class="post-meta">({{ post.date | date: sketch_date_format }})</span>
  </li>
  {% endfor %}
</ul>

