---
layout: default
title: Welcome to my DevSecOps Site
---

# Welcome to my DevSecOps Site

This site demonstrates the implementation of a GitHub Pages site using Jekyll. It contains 5 separate posts detailing DevSecOps principles.

## Blog Posts
{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
