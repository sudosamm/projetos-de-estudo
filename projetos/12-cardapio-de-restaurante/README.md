# 12 — Cardápio de Restaurante

**Parte 2 — HTML + CSS**

## A ideia

O cardápio de uma lanchonete ou restaurante, com categorias (entradas, pratos, bebidas), descrição dos itens e preços.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Fontes do Google Fonts (https://fonts.google.com) — [W3Schools](https://www.w3schools.com/css/css_font_google.asp)
- `text-align`, `text-transform`, `letter-spacing`, `line-height`, `font-weight` — [W3Schools](https://www.w3schools.com/css/css_text.asp)
- Cores em hexadecimal (`#c0392b`) e `rgb()` — [W3Schools](https://www.w3schools.com/css/css_colors_hex.asp)
- `list-style: none` para tirar as bolinhas das listas — [W3Schools](https://www.w3schools.com/css/css_list.asp)
- `border-bottom` com estilo `dashed` ou `dotted` — [W3Schools](https://www.w3schools.com/css/css_border.asp)
- `max-width` + `margin: 0 auto` para centralizar o conteúdo — [W3Schools](https://www.w3schools.com/css/css_max-width.asp)

## Como utilizar

1. Os arquivos `index.html` e `style.css` já estão nesta pasta. O `index.html` tem a estrutura básica (abaixo) e o `style.css` começa vazio.
2. O CSS já está ligado ao HTML pela tag `<link>` dentro do `<head>`. Escreva o HTML dentro do `<body>` e os estilos no `style.css`.
3. Siga o passo a passo e confira o checklist no final.
4. Abra o `index.html` no navegador e aperte F5 a cada mudança salva. Use o F12 (DevTools) para inspecionar os elementos e testar estilos.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Título da página</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- seu código aqui -->

</body>
</html>
```

> Escreva todo o estilo no `style.css`. Evite o atributo `style` no HTML.

## Passo a passo

1. Escolha duas fontes no Google Fonts (uma para títulos, outra para textos) e adicione o `<link>` no `<head>`.
2. Crie as categorias com `<h2>` e os itens com uma lista.
3. Deixe os títulos das categorias em maiúsculas com `text-transform` e afaste as letras com `letter-spacing`.
4. Destaque o preço com outra cor e `font-weight: bold`.
5. Separe cada item com uma borda pontilhada.
6. Limite a largura do cardápio com `max-width: 700px` e centralize.

## Checklist

- [ ] A página usa pelo menos duas fontes diferentes
- [ ] As listas não têm bolinhas
- [ ] O texto é fácil de ler (espaçamento entre linhas confortável)

## Desafio extra

Alinhe o nome do prato à esquerda e o preço à direita usando `display: flex` e `justify-content: space-between` (o projeto 14 explica flexbox). Referência: [W3Schools](https://www.w3schools.com/css/css3_flexbox.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
