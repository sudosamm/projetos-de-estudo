# 18 — Formulário Estilizado

**Parte 2 — HTML + CSS**

## A ideia

Deixar um formulário com aparência moderna e agradável. Você pode reaproveitar o HTML do projeto 06.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `box-sizing: border-box` — evita que o `padding` aumente a largura — [W3Schools](https://www.w3schools.com/css/css3_box-sizing.asp)
- Estilizar `input`, `select`, `textarea` e `button` — [W3Schools](https://www.w3schools.com/css/css_form.asp)
- `:focus` e `outline` — destacar o campo selecionado — [W3Schools](https://www.w3schools.com/css/css_outline.asp)
- `::placeholder` — estilizar o texto de exemplo — [W3Schools](https://www.w3schools.com/cssref/sel_placeholder.php)
- `:invalid` e `:valid` — cores conforme o campo é preenchido — [W3Schools](https://www.w3schools.com/cssref/sel_invalid.php)
- `accent-color` — cor de checkboxes e radios — [W3Schools](https://www.w3schools.com/cssref/css4_pr_accent-color.php)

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

1. Coloque `* { box-sizing: border-box; }` no início do CSS.
2. Deixe os `<label>` em cima dos campos usando `display: block`.
3. Faça todos os campos terem `width: 100%`, `padding` e `border-radius` iguais.
4. Mude a borda do campo quando ele estiver em foco.
5. Mostre uma borda vermelha em campos inválidos e verde em válidos.
6. Pinte os checkboxes e radios com `accent-color`.
7. Coloque o formulário dentro de um card centralizado.

## Checklist

- [ ] Todos os campos têm a mesma largura
- [ ] Fica claro qual campo está selecionado
- [ ] Um e-mail inválido fica com borda vermelha

## Desafio extra

Coloque Nome e Sobrenome lado a lado usando `display: grid` com duas colunas. Referência: [W3Schools](https://www.w3schools.com/css/css_grid.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
