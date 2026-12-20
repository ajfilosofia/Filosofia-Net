---
title: "FJ - O Louco"
layout: blog
css: /css/fj.css
favicon: /img/fj-favicon.jpg
feed: /feed/FJ.xml
---

# FJ - O Louco

![Justin Guevara](/img/Justin-Guevara.jpg)

Estimado leitor,

Esta singela página pretende trazer problemas. Seu propósito é perturbar-lhe e tirar sua paz.
Não no sentido de lhe causar dor e sofrimento, mas de desacomodar-lhe.
Provocar você à necessidade de pensar com as próprias ideias.

Pensar com as próprias ideias... Pensar o que ninguém pensou... Como é possível isso?
Que desafio proponho a você. Que desafio proponho a mim.
Não, não quero lhe convencer de nada. 
Não quero que a lógica triunfe e racionalmente você veja minhas razões.
Nós sabemos que no fundo não é isso que importa.

Eu quero que você sinta os problemas. 
Que ao ser perturbado, sua razão seja mobilizada. 
E pela crise que se apresenta, você encontre a oportunidade.

Para isso, apresentarei aqui considerações sobre temas variados.
Sempre na fronteira do filosófico, e transitando por outras áreas.
E desde já afirmo que aqui a contradição é aceitável, pois não me comprometo com a coerência.

F.J.

# Textos:
{% assign textos = site.categories["FJ"] | reverse %}
<ol>
{% for texto in textos %}
  <li><a href="{{ texto.url | relative_url }}">{{ texto.title }}</a></li>
{% endfor %}
</ol>

<p><a href="{{ page.feed | relative_url }}">Assinar este blog (RSS)</a></p>
