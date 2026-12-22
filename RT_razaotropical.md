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



Apagar:

- [Tradução de "Como cometer erros" de Daniel Dennett](/RT/RT_como-cometer-erros.md).
- [Transcrição de "Afeição" de Bertrand Russell](/RT/RT-afeicao-bertrand-russell.md).
- [Transcrição de "Contra a filosofia" do livro "Sonhos de um teoria final" de Steven Weinberg](/RT/RT-contra-a-filosofia-steven-weinberg.md).
- [Transcrição de "Educação e disciplina" de Bertrand Russell](RT/RT-educacao-e-disciplina-bertrand-russell.md).
