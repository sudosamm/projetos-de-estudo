# 04 — Lista de Favoritos

**Parte 1 — Apenas HTML**

## A ideia

Uma página com seus filmes, livros e jogos favoritos, praticando todos os tipos de lista que o HTML oferece.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<ol>` com os atributos `reversed`, `start` e `type` — [W3Schools](https://www.w3schools.com/tags/tag_ol.asp)
- `<ul>` — lista sem ordem — [W3Schools](https://www.w3schools.com/html/html_lists_unordered.asp)
- Listas dentro de listas (listas aninhadas) — [W3Schools](https://www.w3schools.com/html/html_lists_unordered.asp)
- `<dl>`, `<dt>` e `<dd>` — lista de definições — [W3Schools](https://www.w3schools.com/html/html_lists_other.asp)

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

1. Crie um **Top 5 filmes** em contagem regressiva usando `<ol reversed>`.
2. Crie uma lista de **livros** com `<ul>`. Dentro de cada livro, coloque outra `<ul>` com autor e ano.
3. Crie uma lista de **jogos** numerada com letras usando `<ol type="A">`.
4. Crie um pequeno **glossário** com `<dl>` explicando gêneros (ex.: "RPG", "Ficção científica").

## Checklist

- [ ] O top 5 começa no 5 e termina no 1
- [ ] Existe pelo menos uma lista dentro de outra lista
- [ ] O glossário usa `<dl>`, `<dt>` e `<dd>`

## Desafio extra

Transforme cada item em um link para uma página sobre ele (Wikipedia, por exemplo). Referência: [W3Schools](https://www.w3schools.com/html/html_links.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
