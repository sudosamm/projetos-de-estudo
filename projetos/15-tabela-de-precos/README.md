# 15 — Tabela de Preços

**Parte 2 — HTML + CSS**

## A ideia

Três planos de assinatura (Básico, Pro e Premium) lado a lado, com o plano do meio destacado e um selo de "Mais popular".

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Flexbox para colocar cards lado a lado (`flex: 1`, `flex-wrap`) — [W3Schools](https://www.w3schools.com/css/css3_flexbox_items.asp)
- `position: relative` no card e `position: absolute` no selo — [W3Schools](https://www.w3schools.com/css/css_positioning.asp)
- `transform: scale()` para destacar um card — [W3Schools](https://www.w3schools.com/css/css3_2dtransforms.asp)
- Reaproveitar os estilos de botão do projeto 13 — [W3Schools](https://www.w3schools.com/css/css3_buttons.asp)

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

1. Crie três cards com nome do plano, preço, lista de benefícios e um botão.
2. Coloque os cards dentro de um container com `display: flex` e `gap`.
3. Faça todos terem a mesma largura com `flex: 1`.
4. Adicione a classe `.destaque` no card do meio, com borda colorida e `transform: scale(1.05)`.
5. Crie o selo "Mais popular" posicionado no topo do card com `position: absolute`.

## Checklist

- [ ] Os três cards têm a mesma largura
- [ ] O card do meio chama mais atenção
- [ ] O selo está posicionado sobre a borda do card

## Desafio extra

Adicione `flex-wrap: wrap` e uma largura mínima nos cards para eles irem para a linha de baixo quando a tela ficar estreita. Referência: [W3Schools](https://www.w3schools.com/css/css3_flexbox_container.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
