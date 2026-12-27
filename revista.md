<style>
:root {
  --preto: #000;
  --verde-fundo: #0b2e1b;
  --verde-painel: #061c10;
  --concreto: #b9b8ae;
  --concreto-claro: #e4e3d8;
  --concreto-escuro: #6e7069;
  --texto: #dcdbd0;
  --mono: ui-monospace, "SFMono-Regular", Menlo, Consolas, "Courier New", monospace;
  --pesado: "Arial Black", "Helvetica Neue", Arial, sans-serif;
  --sombra: 12px 12px 0 var(--preto);
  --granulado: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix values='0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .25 0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
/* base */
html { background: var(--preto); }
body { background: var(--verde-fundo); color: var(--texto); font: 17px/1.7 var(--mono); }
.wrapper { max-width: 1100px; }
.page-content { padding: 2.5rem 0; }
::selection { background: var(--concreto); color: var(--preto); }
/* títulos */
h1, h2, .site-title { font-family: var(--pesado); font-weight: 900; text-transform: uppercase; }
h1, h2 { color: var(--concreto-claro); line-height: 1.15; }
h1 { text-align: center !important; font-size: 2.3rem; letter-spacing: -0.02em; padding-bottom: 0.4em; margin-bottom: 0.6em; border-bottom: 8px solid var(--concreto); }
h2 { font-size: 1.15rem; letter-spacing: 0.02em; padding-bottom: 0.35em; margin-top: 1.5em; border-bottom: 4px solid var(--concreto); }
/* logo */
.site-title::before, .site-title::after, h1::before, h1::after { content: "φ"; display: inline-block; vertical-align: middle; font-family: Georgia, "Times New Roman", serif; font-weight: 700; font-size: 1.15em; text-transform: none; }
.site-title::before, h1::before { margin-right: 0.35em; }
.site-title::after, h1::after { margin-left: 0.35em; }
/* cabeçalho e rodapé */
.site-header { background: var(--preto); border: 0; }
.site-header::after { content: ""; display: block; height: 16px; background: repeating-linear-gradient(90deg, var(--concreto-escuro) 0 8px, #3d3f3a 8px 16px); }
.site-title, .site-title:visited { color: var(--concreto-claro); }
.site-nav .page-link { color: var(--texto); text-transform: uppercase; }
.site-nav .page-link:hover { color: var(--preto); }
@media (max-width: 600px) { .site-nav { background: var(--preto); border: 3px solid var(--concreto); border-radius: 0; } }
.site-footer { background: var(--preto); border-top: 8px solid var(--concreto-escuro); margin-top: 2rem; }
.site-footer a, .site-footer a:visited { color: var(--concreto-claro); }
/* links */
a, a:visited { color: var(--concreto-claro); font-weight: 700; text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 4px; }
a:hover { color: var(--preto); background: var(--concreto); text-decoration: none; }
a:focus-visible { outline: 3px solid var(--concreto-claro); outline-offset: 3px; }

/* capa da revista */
.capa { display: flex; flex-direction: column; margin-bottom: 3.5rem; background: var(--granulado) var(--concreto); color: var(--preto); border: 5px solid var(--preto); box-shadow: var(--sombra); overflow: hidden; }
.capa-faixa { display: flex; justify-content: space-between; gap: 1rem; padding: 0.5rem 1.25rem; background: var(--preto); color: var(--concreto-claro); font-size: 0.8rem; letter-spacing: 0.15em; text-transform: uppercase; }
.capa-corpo { display: block; padding: 2rem 1.5rem 1.25rem; }
.capa-titulo { display: block; font-family: var(--pesado); font-weight: 900; text-transform: uppercase; font-size: clamp(2.2rem, 8vw, 5.6rem); line-height: 0.95; letter-spacing: -0.04em; }
.capa-lema { display: block; max-width: 38em; margin-top: 1.25rem; padding-top: 0.75rem; border-top: 6px solid var(--preto); font-weight: 700; }
.capa-base { display: flex; justify-content: space-between; align-items: center; gap: 1rem; margin: 0 1.5rem; padding: 0.9rem 0 1.25rem; border-top: 4px solid var(--preto); font-weight: 700; text-transform: uppercase; }
.capa-base a, .capa-base a:visited { color: var(--preto); }
.capa-base a:hover { color: var(--concreto-claro); background: var(--preto); }
@media (max-width: 520px) { .capa-base { flex-direction: column; align-items: flex-start; } }

/* texto de apresentação */
.texto-revista { background: var(--verde-painel); border: 5px solid var(--concreto); box-shadow: var(--sombra); padding: 1.75rem; margin-bottom: 3.5rem; }
.texto-revista p { margin: 0 0 1.2rem; text-align: left; }
.texto-revista p:first-child::first-letter { float: left; font-family: var(--pesado); font-weight: 900; font-size: 4.4rem; line-height: 0.8; padding: 0.25rem 0.6rem 0 0; color: var(--concreto-claro); text-shadow: 4px 4px 0 var(--preto); }
.texto-revista p:last-child { margin: 1.6rem 0 0; padding-top: 1rem; border-top: 4px solid var(--concreto); font-weight: 700; color: var(--concreto-claro); }
@media (max-width: 700px) { .texto-revista { padding: 1.25rem; } }

/* edições: lajes numeradas (as edições formam uma sequência) */
.edicoes h2 { margin: 0 0 1.75rem; }
.edicoes ul { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin: 0 0 2rem; padding: 0; list-style: none; counter-reset: edicao; }
.edicoes li { position: relative; display: flex; flex-direction: column; justify-content: flex-end; min-height: 260px; margin: 0; padding: 1rem 1.2rem 1.2rem; counter-increment: edicao; background: var(--granulado) var(--concreto); color: var(--preto); border: 5px solid var(--preto); box-shadow: var(--sombra); }
.edicoes li::before { content: counter(edicao, decimal-leading-zero); margin-bottom: auto; font-family: var(--pesado); font-weight: 900; font-size: clamp(3rem, 8vw, 5rem); line-height: 0.9; letter-spacing: -0.05em; }
.edicoes li a, .edicoes li a:visited { display: block; color: var(--preto); font-size: 0.9rem; text-transform: uppercase; text-decoration: none; }
.edicoes li a::after { content: ""; position: absolute; inset: 0; }
.edicoes li strong { display: block; margin-top: 0.5rem; padding-top: 0.5rem; border-top: 4px solid currentColor; font-family: var(--pesado); font-weight: 900; font-size: clamp(1.2rem, 2.8vw, 1.6rem); line-height: 1.15; }
.edicoes li:hover { background: var(--preto); color: var(--concreto-claro); }
.edicoes li:hover a, .edicoes li:hover a:visited { color: var(--concreto-claro); background: none; }
@media (max-width: 700px) { .edicoes ul { grid-template-columns: 1fr; } .edicoes li { min-height: 200px; } }
</style>

<section class="capa" aria-label="Capa">
  <span class="capa-faixa"><span>Periódico de ideias</span><span>Temas mensais</span></span>
  <span class="capa-corpo">
    <span class="capa-titulo">Revista<br>Filosofia-net</span>
    <span class="capa-lema">Produção comunitária e situada do fazer filosófico.</span>
  </span>
  <span class="capa-base">
    <a href="#edicoes">Ver as edições ↓</a>
    <a href="{{ '/' | relative_url }}">Voltar ao início</a>
  </span>
</section>

<div class="texto-revista" markdown="1">

O projeto Filosofia-net nasceu com o objetivo de agregar interessados na prática filosófica em função de um ciberespaço próprio ao diálogo saudável e respeitoso. Sua origem sofre influência da lógica descentralizada do Fediverso, que congrega pessoas em função de seus interesses de forma orgânica.

Rapidamente o projeto começou a crescer. O grupo que surgiu no XMPP agregou uma página na web em que diversas produções passaram a ser publicadas. São textos originais (individuais e coletivos) de variados temas, distribuídos em blogs e seções temáticas. Além das produções escritas, o grupo também conta com leituras coletivas para a discussão. O que enriquece o alcance do debate filosófico.

A revista Filosofia-net surgiu com a intenção de reunir as produções temáticas, que são definidas mensalmente. São temas de interesse que são discutidos e escolhidos de forma coletiva, realizando o ideal de uma produção comunitária e situada do fazer filosófico. Cada um contribui com seu olhar, a partir de suas vivências e repertórios, mostrando como a filosofia está presente na vida cotidiana.

</div>

<div class="edicoes" id="edicoes" markdown="1">

## Edições

- [1ª Edição: **Para quê serve a filosofia?**](/revista/revista-1.md)
- [2ª Edição: **Filosofia atópica**](/revista/revista-2.md)
- [3ª Edição: **Compromissos Filosóficos**](/revista/revista-3.md)

</div>
