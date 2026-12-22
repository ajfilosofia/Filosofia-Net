---
title: "RT - Razão Tropical"
layout: blog
css: /css/rt.css
favicon: /img/fj-favicon.jpg
feed: /feed/RT.xml
---

# Razão Tropical

# Textos:

{% assign textos = site.categories["RT"] | reverse %}
<ol>
{% for texto in textos %}
  <li><a href="{{ texto.url | relative_url }}">{{ texto.title }}</a></li>
{% endfor %}
</ol>

<p><a href="{{ page.feed | relative_url }}">Assinar este blog (RSS)</a></p>

