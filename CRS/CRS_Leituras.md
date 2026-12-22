---
title: "CRS - Leituras"
permalink: /CRS_Leituras/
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

# Leituras

<div class="diaspora-motto">
Encontros com outros autores e outras formas de pensar.
</div>

---
{% assign textos = site.categories["CRS"] | where: "tipo", "leituras" | reverse %}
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
