# 11 — Cartão de Perfil

**Parte 2 — HTML + CSS**

## A ideia

Um card de perfil centralizado na tela, com foto redonda, nome, uma descrição curta e botões de contato. Você pode reaproveitar o HTML do projeto 01.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Ligar um CSS externo com `<link rel="stylesheet" href="style.css">` — [W3Schools](https://www.w3schools.com/css/css_howto.asp)
- Seletores de tag, classe (`.card`) e id (`#foto`) — [W3Schools](https://www.w3schools.com/css/css_selectors.asp)
- `color` e `background-color` — [W3Schools](https://www.w3schools.com/css/css_colors.asp)
- `font-family` e `font-size` — [W3Schools](https://www.w3schools.com/css/css_font.asp)
- Box model: `margin`, `padding`, `border`, `width` — [W3Schools](https://www.w3schools.com/css/css_boxmodel.asp)
- `border-radius` — cantos arredondados — [W3Schools](https://www.w3schools.com/css/css3_borders.asp)
- `box-shadow` — sombra — [W3Schools](https://www.w3schools.com/css/css3_shadows_box.asp)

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

1. Coloque todo o conteúdo dentro de uma `<div class="card">`.
2. Dê uma cor de fundo para o `body` e outra para o `.card`.
3. Limite a largura do card (`width: 320px`) e centralize com `margin: 40px auto`.
4. Deixe a foto redonda com `border-radius: 50%`.
5. Adicione `padding` dentro do card e uma sombra com `box-shadow`.
6. Transforme os links em botões com `background-color`, `padding` e `border-radius`.

## Checklist

- [ ] Nenhum estilo foi escrito no HTML — tudo está no `style.css`
- [ ] A foto está redonda
- [ ] O card está centralizado e tem sombra

## Desafio extra

Crie uma versão escura do card só adicionando uma classe `.escuro` e escrevendo as regras dela no CSS. Referência: [W3Schools](https://www.w3schools.com/css/css_selectors.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
