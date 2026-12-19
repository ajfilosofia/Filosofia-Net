<!-- ===== Sant' Um Único — estilo gótico: fundo grafite, tinta vermelha.
     Colar no topo de cada .md dele (a página principal e cada texto). ===== -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@0,6..96,400..900;1,6..96,400..900&family=Libre+Caslon+Text:ital,wght@0,400;0,700;1,400&family=Grenze+Gotisch:wght@400..800&family=Noto+Serif+JP:wght@400;700&display=swap" rel="stylesheet">

<style>
  :root {
    --fundo: #1F1E20;     /* grafite */
    --vermelho: #EF4B4B;  /* texto: vermelho legível sobre o escuro */
    --sangue: #E8323A;    /* títulos */
    --osso: #E9DCD3;      /* links */
    --fio: #5A1A1E;       /* fios e bordas, vermelho apagado */
    --cinza: #8E878A;
  }

  html, body { background: var(--fundo); }

  body, .markdown-body {
    color: var(--vermelho);
    font-family: "Libre Caslon Text", "Noto Serif JP", Georgia, serif;
  }
  .markdown-body {
    font-size: 18px;
    line-height: 1.75;
    max-width: 38em;
    margin: 0 auto !important;
    padding: 3em 1.5em 4em !important;
  }

  /* Nome do site, discreto no alto */
  .markdown-body > h1:first-child {
    font-family: "Bodoni Moda", Georgia, serif;
    font-size: 0.95em;
    font-weight: 400;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    text-align: center;
    border: 0;
    border-bottom: 1px solid var(--fio);
    padding-bottom: 0.8em;
    margin: 0 0 3em;
  }
  .markdown-body > h1:first-child a { color: var(--cinza); text-decoration: none; }

  /* Demais títulos: Bodoni em caixa-alta espaçada */
  .markdown-body h1:not(:first-child),
  .markdown-body h2,
  .markdown-body h3 {
    font-family: "Bodoni Moda", "Noto Serif JP", Georgia, serif;
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--sangue);
    border: 0;
    border-bottom: 1px solid var(--fio);
    padding-bottom: 0.3em;
    margin: 2.2em 0 1em;
  }
  .markdown-body h1:not(:first-child) { font-size: 1.4em; }
  .markdown-body h2 { font-size: 1.2em; }
  .markdown-body h3 { font-size: 1em; border: 0; }

  /* Título da página: letra gótica */
  .markdown-body > h1:nth-of-type(2) {
    font-family: "Grenze Gotisch", "Bodoni Moda", serif;
    font-weight: 600;
    text-transform: none;
    letter-spacing: 0;
    font-size: 3.4em;
    line-height: 1.1;
    text-align: center;
    color: var(--sangue);
    border: 0;
    margin: 0 0 1.2em;
    text-shadow: 0 0 22px rgba(232, 50, 58, 0.25);
  }

  /* Texto */
  .markdown-body p {
    text-align: left;       /* texto dele é em frases curtas: justificado abriria buracos */
    margin: 0 0 1.1em;
    white-space: pre-line; /* poesia: cada Enter no Obsidian vira quebra de verso no site */
  }
  .markdown-body strong { color: var(--osso); }
  .markdown-body em { color: var(--osso); }

  /* Links em cor de osso, sublinhados em vermelho */
  .markdown-body a {
    color: var(--osso);
    text-decoration: underline;
    text-decoration-color: var(--sangue);
    text-underline-offset: 0.2em;
  }
  .markdown-body a:hover { color: var(--fundo); background: var(--sangue); text-decoration: none; }

  /* Listas com cruz no lugar do marcador */
  .markdown-body ul { list-style: none; padding-left: 1.6em; }
  .markdown-body ul li { position: relative; margin: 0.5em 0; }
  .markdown-body ul li::before {
    content: "†";
    position: absolute;
    left: -1.3em;
    color: var(--sangue);
  }
  .markdown-body ol li::marker { color: var(--sangue); }

  /* Citações */
  .markdown-body blockquote {
    color: var(--osso);
    font-style: italic;
    border-left: 2px solid var(--sangue);
    padding: 0 0 0 1.2em;
    margin: 1.5em 0;
  }

  /* Separador (---): três cruzes */
  .markdown-body hr {
    height: auto;
    background: none;
    border: 0;
    text-align: center;
    margin: 3em 0;
  }
  .markdown-body hr::before {
    content: "† † †";
    color: var(--sangue);
    letter-spacing: 0.6em;
  }

  .markdown-body img { max-width: 100%; filter: grayscale(1) contrast(1.2); border: 1px solid var(--fio); }
  .markdown-body code, .markdown-body pre { background: #2A282B; color: var(--osso); }
  .markdown-body table td, .markdown-body table th { border-color: var(--fio); }
  .markdown-body table tr { background: transparent; }

  /* Notas e rodapé */
  .markdown-body .footnotes { color: var(--cinza); font-size: 0.85em; border-top: 1px solid var(--fio); }
  .markdown-body .footer { border-top: 1px solid var(--fio) !important; color: var(--cinza) !important; }

  ::selection { background: var(--sangue); color: var(--fundo); }

  @media (max-width: 600px) {
    .markdown-body { font-size: 17px; padding: 2em 1.1em 3em !important; }
    .markdown-body > h1:nth-of-type(2) { font-size: 2.5em; }
  }
</style>
<!-- ===== fim do estilo ===== -->

# Das Revelações da Noite ou Notas de uma Filosofia Atópica

[Sant' Um Único](../Sant'_Um_Único.md)

<img width="736" height="736" alt="78a1fc5ae0d837e73007022652fd7ced" src="https://github.com/user-attachments/assets/989ee2a2-8ff2-4e59-bfcf-4ca94c769ae3" />

>  "Muitas vezes, Pedro, você fala
> Sempre a se queixar da solidão
> Quem te fez com ferro, fez com fogo, Pedro
> É pena que você não sabe não" — Raul Seixas (Meu amigo Pedro)

**O Que a Deusa me disse?**

Quando disseram a mim sobre uma filosofia atópica, ou seja, de tentarmos dizer algo sobre o indizível... eu pensei ser um absurdo total e deixei-me deitar sem saber do que se tratava claramente.
Então me furta a paz pelo ouvido, um espírito mais indecente e misterioso no mundo: a filha do Caos, Nix. 

_"Na profundeza mais sombria,
emerge a Grande Sabedoria
que as Verdades não afunila
e todo ouvido a ela se inclina."_

Os segredos de Nix que ela disse a mim, são sobre a natureza do fugaz. A consciência se espanta com o que é incontrolável e foge de si e dali que a filosofia vai se desenvolver a luz de Éter que ilumina a alma do homem. A noite revela seu parceiro Érebo, que é a profundeza sombria, o que pensamos como atópos.
Lembremos do Eros primordial...

_"No Caos havia a escuridão,
Então o Amor tocou no coração
e a noite fez da profundeza estéril,
luz que clareia o que é pueril."_

Então pelo próprio amor da noite e de seu parceiro, o Amor forma a luz e permite então termos o lugar onde o espírito se dá.

_"Há algo?
Claro que há.
Ilumine, mago!
Aqui tu está."_

A deusa então, depois de contar sua história, me diz sobre os limites do pensamento e que o Amor justifica por si mesmo as formas que dá ao informe pela união de Nix e Érebo.

_"Mago, não podes me ver.
Poderias tu enxergar sem luz?
Suas inclinações já ditaram seu destino.
Aceite o que dizem as moiras, menino._

_Eros permitiu que as irmãs nascessem
pois sabia que sem elas tudo desabaria,
de que aquela forte luz da paixão valeria?
Se aproveitá-la os espíritos não pudessem?"_

Ela me fez enxergar a vertigem da nossa mente, revelou a mim aquilo mais profundo sobre o lugar que estamos.
Ela me contou que nascemos em algum lugar, mas esse lugar é estranho ao espírito que então espantado concebe Luz para se encontrar. Dando a si o lugar, mas em troca, esquecendo de onde nasceu como fosse tudo uma vertigem anterior às formas que o Amor lhe trouxe. Então a filosofia que fala sobre o atópico, ou, quando tenta o encontrar... só pode calar. Não porque é simplesmente impossível, mas porque o contrário é irreverente. Então nós aceitamos a coisa em sua "assimeza", em sua talidade, por amor ao lugar que estamos, basta sabermos que este lugar é só uma luz nascida de uma noite hostil, cuja beleza espanta os espíritos pela eternidade. Tanto que tudo ao vê-la, rompe com o que a luz revela de seu próprio passado obscuro. Diz a deusa:

_"A luz nascida de mim
nada pode contra minha hostilidade.
Sou escuridão sem fim,
Sou o fim da certeza e da verdade."_
