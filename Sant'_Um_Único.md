---
title: "Sant' Um Único"
layout: blog
css: /css/sant.css
favicon: /img/fj-favicon.jpg
feed: /feed/SANT.xml.
---

# Sant' Um Único

# Textos

{% assign textos = site.categories["SANT"] | reverse %}
<ol>
{% for texto in textos %}
  <li><a href="{{ texto.url | relative_url }}">{{ texto.title }}</a></li>
{% endfor %}
</ol>

<p><a href="{{ page.feed | relative_url }}">Assinar este blog (RSS)</a></p>
