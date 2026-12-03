# 14 — Barra de Navegação

**Parte 2 — HTML + CSS**

## A ideia

Um cabeçalho como os de sites reais: logo à esquerda, menu à direita e destaque na página atual.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `display: flex`, `justify-content`, `align-items` e `gap` — [W3Schools](https://www.w3schools.com/css/css3_flexbox_container.asp)
- Zerar o estilo de listas (`list-style: none`, `margin: 0`, `padding: 0`) — [W3Schools](https://www.w3schools.com/css/css_navbar.asp)
- `text-decoration: none` nos links — [W3Schools](https://www.w3schools.com/css/css_text_decoration.asp)
- `position: sticky` + `top: 0` — menu que fica fixo ao rolar — [W3Schools](https://www.w3schools.com/css/css_positioning.asp)
- Classe `.ativo` para marcar a página atual — [W3Schools](https://www.w3schools.com/css/css_navbar_horizontal.asp)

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

1. Monte um `<header>` com um logo (texto ou imagem) e um `<nav>` com uma `<ul>` de links.
2. Use `display: flex` no `<header>` com `justify-content: space-between` para separar logo e menu.
3. Use `display: flex` também na `<ul>` para os itens ficarem lado a lado, com `gap` entre eles.
4. Tire o sublinhado dos links e mude a cor no `:hover`.
5. Crie a classe `.ativo` com um sublinhado ou cor diferente.
6. Coloque bastante texto abaixo do menu e deixe o `<header>` com `position: sticky`.

## Checklist

- [ ] Logo e menu estão na mesma linha, em lados opostos
- [ ] Logo e links estão alinhados verticalmente
- [ ] O menu continua visível ao rolar a página

## Desafio extra

Crie um submenu que aparece ao passar o mouse em um item, usando `position: absolute` e `display: none` / `display: block`. Referência: [W3Schools](https://www.w3schools.com/css/css_dropdowns.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
