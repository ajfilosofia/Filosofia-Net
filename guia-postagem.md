# Guia de postagem — Filosofia-Net

Como publicar um texto nos blogs do site. Este guia é para autores que **não** têm acesso de administrador ao repositório.

## 1. Antes de começar

- Crie uma conta gratuita em github.com.
- Você escreve o texto em Markdown. Não precisa instalar nenhum programa.
- Você só cria o arquivo do texto. A lista do blog, a página inicial e o RSS se atualizam sozinhos.
- O mantenedor (a pessoa que administra o repositório) revisa o seu texto. Só depois da aprovação ele vai ao ar.

Repositório: https://github.com/ajfilosofia/Filosofia-Net

## 2. Onde fica o arquivo

Cada texto é um arquivo `.md`. Ele fica na pasta `_posts` do seu blog.

| Blog | Pasta do arquivo | Página do blog |
| --- | --- | --- |
| FJ - O Louco | `FJ/_posts/` | `/FJ_O_Louco/` |
| Sant’ Um Único | `SANT/_posts/` | `/Sant'_Um_Único/` |
| RFZ - O Espírito Zombeteiro | `RFZ/_posts/` | `/RFZ_O_Espírito_Zombeteiro/` |
| CRS - Diáspora | `CRS/_posts/` | `/CRS_Diaspora/` |
| RT - Razão Tropical | `RT/_posts/` | `/RT_razaotropical/` |

A pasta `_posts` começa com sublinhado. Escreva exatamente assim.

## 3. Nome do arquivo

Use este formato: `AAAA-MM-DD-nome-do-texto.md`

Exemplo: `2026-12-22-a-dose-certa.md`

Regras:

1. A data é o dia da publicação. Escreva ano, mês e dia, nesta ordem.
2. Não use data futura. O site não publica textos com data futura.
3. O nome usa só letras minúsculas, números e hífen.
4. Não use acento, espaço, apóstrofo ou sublinhado no nome.
5. O arquivo termina em `.md`.

O nome vira o endereço do texto. O arquivo `2026-12-22-a-dose-certa.md` na pasta `FJ` abre em `/fj/a-dose-certa/`.

| Certo | Errado |
| --- | --- |
| `2026-12-22-a-dose-certa.md` | `2026-12-22-A Dose Certa.md` (maiúsculas e espaços) |
| `2026-12-22-sinedoque.md` | `2026-12-22-sinédoque.md` (acento) |
| `2026-12-22-nem-doeu.md` | `Nem_Doeu.md` (sem data) |

## 4. Início do arquivo (cabeçalho)

O arquivo começa com um cabeçalho entre duas linhas `---`:

```
---
title: "Título do texto"
---
```

Regras:

- A primeira linha do arquivo é `---`. Não deixe linha em branco antes dela.
- Escreva o título entre aspas duplas retas (“), sempre.
- Se o título já tem aspas, use aspas curvas (“ ”) dentro dele.
- Não escreva `layout`, `css`, `<link>` nem `<style>`. O site coloca o estilo sozinho.

**Atenção:** um erro neste cabeçalho pode impedir que o site inteiro se atualize. Um título com dois pontos (:) e sem aspas causa esse erro.

**Só no CRS - Diáspora:** adicione o campo `tipo`. Ele define em qual seção o texto aparece.

```
---
title: "Título do texto"
tipo: cronica
---
```

Valores possíveis: `cronica`, `ensaio`, `fragmento`, `leitura`. Escreva em minúsculas e sem acento.

## 5. Corpo do texto

O site não escreve o título na página. Escreva-o você mesmo, com `#`, no começo do texto. Exemplo:

```
---
title: "Título do texto"
---

[← Voltar para FJ - O Louco](/FJ_O_Louco/)

# Título do texto

### Nome do autor

Primeiro parágrafo.

Segundo parágrafo.
```

Dica: **copie um texto antigo do seu blog** e troque o conteúdo. Assim você mantém o mesmo começo e o mesmo fim (link de volta, rodapé e outros blocos). Isso vale principalmente para o CRS e o SANT, que têm blocos próprios.

### Formatação (Markdown)

| Para escrever | Digite |
| --- | --- |
| Título | `# Título` |
| Subtítulo | `## Subtítulo` |
| Negrito | `**texto**` |
| Itálico | `*texto*` |
| Citação | `> texto` |
| Lista | `- item` |
| Lista numerada | `1. item` |
| Linha separadora | `---` |
| Link | `[texto](endereço)` |
| Imagem | `![descrição](/img/nome.jpg)` |
| Nota de rodapé | `[^1]` no texto e `[^1]: nota` no fim do arquivo |
| Quebra de linha (versos) | dois espaços no fim da linha |

Para separar dois parágrafos, deixe uma linha em branco entre eles.

### Links

- Link para outro texto do site: `/pasta-do-blog-em-minusculas/nome-do-texto/`. Exemplo: `[incômodo](/fj/para-que-filosofia/)`. Não escreva a data.
- Link para a página de um blog: use o endereço da tabela da seção 2.
- Link para outro site: escreva o endereço completo, com `https://`.
- Os links do site começam sempre com `/`. Não use `ajfilosofia.github.io/Filosofia-Net/`. Esse endereço não existe mais.

### Imagens

1. Escolha um nome sem espaço e sem acento, em minúsculas: `minha-foto.jpg`.
2. Reduza a imagem antes (até cerca de 500 KB).
3. Envie a imagem para a pasta `img/` do repositório (seção 6).
4. No texto, escreva `![Descrição da imagem](/img/minha-foto.jpg)`. A descrição ajuda quem usa leitor de tela.

## 6. Como enviar o texto

1. Abra a pasta `_posts` do seu blog no repositório.
2. Clique em **Add file** e em **Create new file**.
3. Escreva o nome do arquivo e cole o conteúdo.
4. Clique em **Commit changes…**. Escolha **Create a new branch for this commit and start a pull request**. Confirme. Assim o mantenedor revisa o texto antes de publicar.
5. Use **Commit directly to the main branch** só se o mantenedor combinou isso com você. Nesse caso o texto vai ao ar logo.

Para imagens, abra a pasta `img`, clique em **Add file** e em **Upload files**.

**ALTERNATIVAMENTE:** Você pode enviar o arquivo formatado direto no grupo que o administrador carrega no site para você.

### 6.1 Editar um texto já publicado

1. Abra o arquivo do texto.
2. Clique no ícone de lápis (**Edit this file**).
3. Faça a mudança e envie como na seção 6.
4. Não mude o nome do arquivo nem a data. Isso muda o endereço do texto e quebra os links.

## 7. Depois do envio

1. O mantenedor revisa. Ele pode pedir mudanças. Faça as mudanças no mesmo pull request: abra o arquivo, edite e envie. O pull request se atualiza sozinho.
2. Quando o mantenedor aprova, o site se atualiza em alguns minutos.
3. Abra o site e aperte **Ctrl+F5**. Confira estes itens:
   - O texto aparece na lista do blog.
   - O texto abre com o estilo do blog.
   - O link de volta funciona.

O RSS do blog e o RSS do site também se atualizam sozinhos.

## 8. Se algo der errado

| Problema | Causa provável | Solução |
| --- | --- | --- |
| O texto não aparece na lista | Data futura, arquivo fora da pasta `_posts` ou nome sem `.md` | Corrija a data, a pasta ou o nome |
| O texto abre sem estilo | Cabeçalho ausente ou com erro | Confira as duas linhas `---` no início |
| O site inteiro não atualiza | Erro no cabeçalho, por exemplo título sem aspas | Corrija o título e avise o mantenedor |
| Erro 404 em um link | Link sem `/` no início, ou com o endereço antigo | Use `/blog/nome-do-texto/` |
| A imagem não aparece | Nome ou pasta errados. As maiúsculas contam: `Foto.JPG` não é `foto.jpg` | Confira o nome e o caminho |
| (CRS) O texto não aparece na página da seção | Falta o `tipo`, ou o valor está errado | Use `cronica`, `ensaio`, `fragmento` ou `leitura` |

## 9. O que só o mantenedor faz

- Criar um blog novo.
- Mudar o estilo (CSS), o favicon ou o layout.
- Mudar as configurações do site.

Se você precisa de uma dessas mudanças, peça ao mantenedor.

## 10. Lista de verificação antes de enviar

- O arquivo está em `NOME/_posts/`.
- O nome é `AAAA-MM-DD-nome.md`, em minúsculas, sem acento nem espaço.
- A data não é futura.
- A primeira linha é `---`, e o `title` tem aspas duplas.
- No CRS, o campo `tipo` existe e tem um valor válido.
- O texto tem o título com `#` e o link de volta.
- Todos os links começam com `/` ou com `https://`.
- As imagens estão na pasta `img/`.
