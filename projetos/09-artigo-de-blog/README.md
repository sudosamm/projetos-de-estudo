# 09 — Artigo de Blog

**Parte 1 — Apenas HTML**

## A ideia

Um post de blog sobre qualquer assunto, usando as tags semânticas certas para cada parte da página.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<header>`, `<nav>`, `<main>` e `<footer>` — grandes áreas da página — [W3Schools](https://www.w3schools.com/html/html5_semantic_elements.asp)
- `<article>` e `<section>` — o conteúdo do post — [W3Schools](https://www.w3schools.com/tags/tag_article.asp)
- `<aside>` — conteúdo lateral (posts relacionados, sobre o autor) — [W3Schools](https://www.w3schools.com/tags/tag_aside.asp)
- `<time datetime="...">` — data de publicação — [W3Schools](https://www.w3schools.com/tags/tag_time.asp)
- `<meta name="description">` e `lang="pt-BR"` — [W3Schools](https://www.w3schools.com/tags/tag_meta.asp)

## Como utilizar

1. O arquivo `index.html` já está nesta pasta com a estrutura básica (abaixo). Escreva seu código dentro do `<body>`.
2. Siga o passo a passo e confira o checklist no final.
3. Abra o `index.html` no navegador (duplo clique no arquivo) e aperte F5 a cada mudança salva.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Título da página</title>
</head>
<body>

  <!-- seu código aqui -->

</body>
</html>
```

> Nesta parte é **só HTML**: nada de CSS, nem o atributo `style`. O foco é a estrutura. Não se preocupe se a página parecer "feia".

## Passo a passo

1. Monte o `<header>` com o nome do blog e um `<nav>`.
2. Dentro do `<main>`, crie um `<article>` com título, autor e data usando `<time>`.
3. Divida o texto do artigo em pelo menos 3 `<section>`, cada uma com um `<h2>`.
4. Crie um `<aside>` com uma lista de posts relacionados.
5. Termine com um `<footer>` com direitos autorais (`&copy;`).

## Checklist

- [ ] Nenhuma `<div>` foi usada — só tags semânticas
- [ ] A página tem `<meta name="description">`
- [ ] A data usa `<time>` com o atributo `datetime`

## Desafio extra

Cole o seu código no validador oficial (https://validator.w3.org/#validate_by_input) e corrija todos os erros.

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
