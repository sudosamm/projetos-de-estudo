# 16 — Galeria em Grade

**Parte 2 — HTML + CSS**

## A ideia

Uma galeria de fotos organizada em grade com CSS Grid, com algumas fotos maiores que outras. Você pode reaproveitar as imagens do projeto 07.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `display: grid` e `grid-template-columns` — [W3Schools](https://www.w3schools.com/css/css_grid.asp)
- A função `repeat()` e a unidade `fr` — [W3Schools](https://www.w3schools.com/css/css_grid_container.asp)
- `gap` — espaço entre os itens — [W3Schools](https://www.w3schools.com/css/css_grid_container.asp)
- `object-fit: cover` e `aspect-ratio` — imagens do mesmo tamanho sem distorcer — [W3Schools](https://www.w3schools.com/css/css3_object-fit.asp)
- `grid-column: span 2` e `grid-row: span 2` — itens maiores — [W3Schools](https://www.w3schools.com/css/css_grid_item.asp)
- `overflow: hidden` + `transform` para zoom no hover — [W3Schools](https://www.w3schools.com/css/css_overflow.asp)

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

1. Coloque as imagens dentro de uma `<div class="galeria">`.
2. Defina `display: grid` e `grid-template-columns: repeat(3, 1fr)`.
3. Faça as imagens ocuparem 100% da largura da célula, com `aspect-ratio: 1` e `object-fit: cover`.
4. Escolha uma imagem para ocupar duas colunas e outra para ocupar duas linhas.
5. Adicione um zoom suave ao passar o mouse sem a imagem sair da célula.

## Checklist

- [ ] As imagens não ficam esticadas nem achatadas
- [ ] Existe espaço igual entre todas as imagens
- [ ] Pelo menos uma imagem é maior que as outras

## Desafio extra

Troque as colunas fixas por `repeat(auto-fit, minmax(200px, 1fr))` e veja a grade se ajustar sozinha ao tamanho da janela. Referência: [W3Schools](https://www.w3schools.com/css/css_grid_container.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
