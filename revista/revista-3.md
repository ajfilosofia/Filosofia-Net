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
h1 { text-align: center !important; font-size: 2.3rem; letter-spacing: -0.02em; padding-bottom: 0.4em; margin-bottom: 1.2em; border-bottom: 8px solid var(--concreto); }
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
/* imagem de capa */
.figura { margin-bottom: 3.5rem; }
.figura p { margin: 0; }
.figura img { display: block; width: 100%; max-width: 420px; height: auto; margin: 0 auto; border: 5px solid var(--concreto); box-shadow: var(--sombra); }
/* texto de apresentação */
.texto-revista { background: var(--verde-painel); border: 5px solid var(--concreto); box-shadow: var(--sombra); padding: 1.75rem; margin-bottom: 3.5rem; }
.texto-revista p { margin: 0 0 1.2rem; text-align: left; }
.texto-revista p:first-child::first-letter { float: left; font-family: var(--pesado); font-weight: 900; font-size: 4.4rem; line-height: 0.8; padding: 0.25rem 0.6rem 0 0; color: var(--concreto-claro); text-shadow: 4px 4px 0 var(--preto); }
.texto-revista p:last-child { margin: 1.6rem 0 0; padding-top: 1rem; border-top: 4px solid var(--concreto); font-weight: 700; color: var(--concreto-claro); }
/* textos da edição: blocos numerados */
.textos { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; counter-reset: texto; margin-bottom: 2rem; }
.textos h2 { grid-column: 1 / -1; margin: 0 0 0.5rem; }
.textos p { position: relative; display: flex; flex-direction: column; margin: 0; padding: 1rem 1.2rem 1.2rem; font-size: 0; counter-increment: texto; background: var(--granulado) var(--concreto); color: var(--preto); border: 5px solid var(--preto); box-shadow: var(--sombra); }
.textos p::before { content: counter(texto, decimal-leading-zero); display: block; font-family: var(--pesado); font-weight: 900; font-size: 2.7rem; line-height: 0.95; letter-spacing: -0.04em; }
.textos strong { display: block; margin-top: 0.7rem; font-family: var(--pesado); font-weight: 900; font-size: clamp(1.05rem, 2.6vw, 1.35rem); line-height: 1.2; text-transform: uppercase; }
.textos strong a, .textos strong a:visited { color: var(--preto); text-decoration: none; }
.textos strong a::after { content: ""; position: absolute; inset: 0; }
.textos strong a:hover { background: none; }
.textos em { display: block; margin-top: 0.9rem; padding-top: 0.45rem; border-top: 4px solid currentColor; font-style: normal; font-weight: 700; font-size: 0.9rem; line-height: 1.4; text-transform: uppercase; }
.textos p:hover { background: var(--preto); color: var(--concreto-claro); }
.textos p:hover strong a, .textos p:hover strong a:visited { color: var(--concreto-claro); }
/* telas pequenas */
@media (max-width: 700px) {
  h1 { font-size: 1.7rem; }
  .texto-revista { padding: 1.25rem; }
  .textos { grid-template-columns: 1fr; }
}
</style>
# Revista Filosofia-net #3

<div class="figura">
  <p><img src="../img/revista3.jpg" alt="O homem diante da natureza"></p>
</div>

<div class="texto-revista">
  <h2>Compromissos Filosóficos (Sobre a Literalidade dos Conceitos Filosóficos):</h2>
  <p>Este tema foi pensado por meio de uma conversa referente a possibilidade da existência de um "Genius Loci", algo análogo a uma psykhé só que seria de um ambiente.</p>
  <p>Então entramos na discussão sobre Literalidade e Realidade, uma possível percepção é de que a literalidade é a descrição natural do fenômeno enquanto a realidade é a descrição existencial do fenômeno. Para ser mais claro: dizer que empurrei uma bola com a barriga pode ter duas maneiras de dizer. 1. Eu empurrei com a barriga de facto (literal) 2. Eu dei um jeito sem os meios adequados (real).</p>
  <p>Tudo que é literal é real, mas não necessariamente o contrário nesse contexto.</p>
  <p>Essa diferenciação, ainda assim, é algo a se pensar, devido a uma questão de ser possível pensar em algo que necessariamente diferencie o que é literal e o que é real no discurso. Então isso é o que irá alcançar o tema: Quais são os compromissos da filosofia com os seus conceitos? É possível existir uma diferença necessária entre literal e real?</p>
</div>

<section class="textos">
  <h2>Textos</h2>
  <p><strong><a href="/fj/compromisso-filosofia/">O comprometimento da filosofia</a></strong> - <em>F.J.</em></p>
  <p><strong><a href="https://comuna.social.br/b/nomos/literalidade-e-realidade">Literalidade &amp; Realidade</a></strong> - <em>Sirius</em></p>
  <p><strong><a href="/crs/antes-da-pergunta/">Antes da pergunta</a></strong> - <em>CRS</em></p>
</section>
