# 19 — Currículo Online

**Parte 2 — HTML + CSS**

## A ideia

Um currículo com layout de duas colunas: uma barra lateral (foto, contato, habilidades) e o conteúdo principal (resumo, experiência, formação).

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Grid de duas colunas (`grid-template-columns: 280px 1fr`) — [W3Schools](https://www.w3schools.com/css/css_grid_container.asp)
- Barras de habilidade feitas com `<div>` e `width` em porcentagem — [W3Schools](https://www.w3schools.com/howto/howto_css_skill_bar.asp)
- Linha do tempo com `border-left` — [W3Schools](https://www.w3schools.com/howto/howto_css_timeline.asp)
- Pseudo-elementos `::before` e `::after` — [W3Schools](https://www.w3schools.com/css/css_pseudo_elements.asp)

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

1. Divida a página em `<aside>` (barra lateral) e `<main>` (conteúdo) dentro de um container com `display: grid`.
2. Dê uma cor de fundo diferente para a barra lateral.
3. Na barra lateral, coloque foto, contatos e uma lista de habilidades.
4. Para cada habilidade, crie uma barra: uma `<div>` de fundo cinza com outra `<div>` dentro, com `width` igual ao seu nível (ex.: `70%`).
5. Na experiência, crie uma linha do tempo com `border-left` e use `::before` para desenhar uma bolinha em cada item.

## Checklist

- [ ] As duas colunas ficam lado a lado
- [ ] As barras de habilidade mostram níveis diferentes
- [ ] A linha do tempo tem uma bolinha em cada item

## Desafio extra

Crie uma versão para impressão com `@media print` (fundo branco, sem sombras) e teste com Ctrl+P. Referência: [W3Schools](https://www.w3schools.com/css/css3_mediaqueries.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
