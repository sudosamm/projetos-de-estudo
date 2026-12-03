# 03 — Página Sobre Mim

**Parte 1 — Apenas HTML**

## A ideia

Uma página pessoal contando quem você é, seus hobbies, o que está estudando e seus objetivos, com um sumário no topo para navegar entre as seções.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<h1>` a `<h3>` — organização em seções — [W3Schools](https://www.w3schools.com/html/html_headings.asp)
- `<p>`, `<br>` — textos e quebra de linha — [W3Schools](https://www.w3schools.com/html/html_paragraphs.asp)
- `<strong>`, `<em>`, `<mark>` — formatação de texto — [W3Schools](https://www.w3schools.com/html/html_formatting.asp)
- `id` nos títulos e links âncora (`href="#id"`) — [W3Schools](https://www.w3schools.com/html/html_links_bookmarks.asp)
- Comentários `<!-- assim -->` para organizar o código — [W3Schools](https://www.w3schools.com/html/html_comments.asp)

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

1. Crie as seções: **Quem sou eu**, **Hobbies**, **O que estou estudando** e **Objetivos**, cada uma com um `<h2>`.
2. Dê um `id` para cada `<h2>`, por exemplo `<h2 id="hobbies">`.
3. No topo da página, crie um sumário com links que levam até cada seção (`<a href="#hobbies">`).
4. No fim de cada seção, coloque um link **Voltar ao topo**.
5. Use `<mark>` para destacar uma palavra importante em cada seção.

## Checklist

- [ ] O sumário leva até cada seção ao clicar
- [ ] Todas as seções têm um link para voltar ao topo
- [ ] O código tem comentários separando as partes

## Desafio extra

Adicione sua frase favorita usando `<blockquote>` e o nome do autor com `<cite>`. Referência: [W3Schools](https://www.w3schools.com/html/html_quotation_elements.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
