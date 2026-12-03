# 20 — Portfólio Responsivo

**Parte 2 — HTML + CSS**

## A ideia

Projeto final: um portfólio apresentando você e os projetos deste repositório, que funcione bem no celular, no tablet e no computador.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` — [W3Schools](https://www.w3schools.com/css/css_rwd_viewport.asp)
- Media queries (`@media (min-width: 768px) { ... }`) — [W3Schools](https://www.w3schools.com/css/css_rwd_mediaqueries.asp)
- Abordagem *mobile first* — escrever primeiro o CSS do celular — [W3Schools](https://www.w3schools.com/css/css_rwd_mediaqueries.asp)
- Flexbox e Grid juntos — [W3Schools](https://www.w3schools.com/css/css3_flexbox_responsive.asp)
- `max-width: 100%` em imagens — [W3Schools](https://www.w3schools.com/css/css_rwd_images.asp)
- Modo de dispositivo do navegador (F12 → ícone de celular)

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

1. Monte a página com: cabeçalho e menu, apresentação, grade de projetos, contato e rodapé.
2. Escreva o CSS pensando no celular primeiro: tudo em uma coluna, menu um embaixo do outro.
3. Crie uma media query para telas a partir de 768px: menu em linha e projetos em 2 colunas.
4. Crie outra para telas a partir de 1024px: projetos em 3 colunas.
5. Na grade de projetos, use os prints (`print.png`) das pastas dos outros projetos.
6. Teste no modo de dispositivo do navegador e, se possível, no seu celular.

## Checklist

- [ ] Nada fica cortado ou com rolagem lateral no celular
- [ ] O layout muda em pelo menos dois tamanhos de tela
- [ ] As imagens nunca ficam maiores que a tela

## Desafio extra

Publique o portfólio (ou este repositório inteiro) no GitHub Pages e coloque o link no seu perfil.

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
