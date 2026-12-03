# 17 — Landing Page de Produto

**Parte 2 — HTML + CSS**

## A ideia

Uma página de apresentação de um produto ou aplicativo fictício, com uma seção de abertura chamativa, benefícios, depoimentos, chamada final e rodapé.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Variáveis CSS (`:root { --cor-principal: ... }` e `var()`) — [W3Schools](https://www.w3schools.com/css/css3_variables.asp)
- `background-image` e `background-size: cover` — [W3Schools](https://www.w3schools.com/css/css3_backgrounds.asp)
- `linear-gradient()` — fundo em degradê — [W3Schools](https://www.w3schools.com/css/css3_gradients.asp)
- `min-height: 100vh` — seção do tamanho da tela — [W3Schools](https://www.w3schools.com/css/css_units.asp)
- Centralizar conteúdo com flexbox — [W3Schools](https://www.w3schools.com/css/css_align.asp)
- Unidades `rem`, `%` e `vh` — [W3Schools](https://www.w3schools.com/css/css_units.asp)
- Classe `.container` com largura máxima reaproveitada em todas as seções — [W3Schools](https://www.w3schools.com/css/css_max-width.asp)
- `scroll-behavior: smooth` — rolagem suave nos links âncora — [W3Schools](https://www.w3schools.com/cssref/pr_scroll-behavior.php)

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

1. Defina as cores principais da página como variáveis no `:root`.
2. Crie a seção de abertura (hero) com `min-height: 100vh`, um fundo em gradiente ou imagem, título grande e botão.
3. Centralize o conteúdo da abertura na vertical e na horizontal com flexbox.
4. Crie uma seção de **benefícios** com 3 cards lado a lado.
5. Crie uma seção de **depoimentos** com fundo de cor diferente.
6. Termine com uma chamada final ("Comece agora") e um rodapé.
7. Faça o botão da abertura levar até a chamada final com rolagem suave.

## Checklist

- [ ] Mudar uma variável no `:root` muda a cor em toda a página
- [ ] A seção de abertura ocupa a tela inteira
- [ ] O conteúdo de todas as seções tem a mesma largura máxima

## Desafio extra

Monte o rodapé com 3 colunas de links usando flexbox ou grid. Referência: [W3Schools](https://www.w3schools.com/css/css3_flexbox.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
