---
title: "CRS - Fragmentos"
layout: blog
permalink: /CRS_Fragmentos/
css: /css/crs.css
favicon: /img/fj-favicon.jpg
feed: /feed/CRS.xml
---

<div class="diaspora-header">
  <div class="diaspora-network">FILOSOFIA-NET</div>
  <div class="diaspora-initials">CRS</div>
  <h1 class="diaspora-title">Diáspora</h1>
  <div class="diaspora-fields">PSICOLOGIA · FILOSOFIA · LITERATURA</div>
  <nav class="diaspora-menu">
   <a href="https://filonet.org/CRS_Diaspora/">Início</a>
    <a href="/CRS_Cronicas/">Crônicas</a>
    <a href="/CRS_Ensaios/">Ensaios</a>
    <a href="/CRS_Fragmentos/">Fragmentos</a>
    <a href="/CRS_Leituras/">Leituras</a>
    <a href="/CRS_Sobre/">Sobre</a>
  </nav>
</div>

# Fragmentos

<div class="diaspora-motto">
Pensamentos em movimento.
</div>

---

{% assign textos = site.categories["CRS"] | where: "tipo", "fragmento" | reverse %}
{% if textos.size > 0 %}
<ol>
{% for texto in textos %}
  <li><a href="{{ texto.url | relative_url }}">{{ texto.title }}</a></li>
{% endfor %}
</ol>
{% else %}
<p>Ainda não há textos nesta seção.</p>
{% endif %}

---

<div class="diaspora-footer">
CRS — Diáspora · Filosofia-Net
</div>
