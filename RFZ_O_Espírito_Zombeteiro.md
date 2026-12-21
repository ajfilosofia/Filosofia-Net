---
title: "RFZ - O Espírito Zombeteiro"
layout: blog
css: /css/rfz.css
favicon: /img/fj-favicon.jpg
feed: /feed/RFZ.xml
---

## Rfz- O Espírito Zombeteiro[^1]

- Ensaios
{% assign textos = site.categories["RFZ"] | reverse %}
<ol>
{% for texto in textos %}
  <li><a href="{{ texto.url | relative_url }}">{{ texto.title }}</a></li>
{% endfor %}
</ol>

<p><a href="{{ page.feed | relative_url }}">Assinar este blog (RSS)</a></p>

- A Máquina Do Sentido - Teoria Não Universal Pós-Secular Da Percepção
	- [Elementos Pré-Textuais](/RFZ/RFZ_Pré-Textuais)
	- [Nota Metodológica](/RFZ/RFZ_Nota_Metodológica)
	- [Cap. 3 - O Colar Budista](/RFZ/RFZ_O_Colar_Budista)
- Poesia
	- [Prosa & Verso](https://lacra.ia.br/rafzmilhomens/) 
- Astrologia
	- [Estrelas, cartas e caminhos](https://rafaelmmilhomens.com/astrologia/)

[^1]: Sobre Rfz: [https://rafaelmmilhomens.com/sobre/](https://rafaelmmilhomens.com/sobre/)
