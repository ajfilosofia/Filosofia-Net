---
title: "CRS - Crônicas"
permalink: /CRS_Cronicas/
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

# Crônicas

<div class="diaspora-motto">
A experiência cotidiana e sua elaboração literária.
</div>

---

{% assign textos = site.categories["CRS"] | where: "tipo", "cronica" | reverse %}
<ol>
{% for texto in textos %}
  <li><a href="{{ texto.url | relative_url }}">{{ texto.title }}</a></li>
{% endfor %}
</ol>

---

<div class="diaspora-footer">
CRS — Diáspora · Filosofia-Net
</div>
