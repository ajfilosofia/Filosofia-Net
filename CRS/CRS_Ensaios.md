---
title: "CRS - Ensaios"
permalink: /CRS_Ensaios/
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

# Ensaios

<div class="diaspora-motto">
Investigações e reflexões sobre a existência, o sujeito e a sociedade.
</div>

---

{% assign textos = site.categories["CRS"] | where: "tipo", "ensaio" | reverse %}
<ol>
{% for texto in textos %}
  <li><a href="{{ texto.url | relative_url }}">{{ texto.title }}</a></li>
{% endfor %}
</ol>
---

<div class="diaspora-footer">
CRS — Diáspora · Filosofia-Net
</div>
