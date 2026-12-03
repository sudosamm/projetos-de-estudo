# 01 — Cartão de Visita

**Parte 1 — Apenas HTML**

## A ideia

Uma página simples que funciona como um cartão de visita digital: seu nome, o que você faz, uma foto e formas de contato.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Estrutura básica: `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` — [W3Schools](https://www.w3schools.com/html/html_intro.asp)
- `<title>` — o texto que aparece na aba do navegador — [W3Schools](https://www.w3schools.com/tags/tag_title.asp)
- `<h1>` e `<h2>` — títulos — [W3Schools](https://www.w3schools.com/html/html_headings.asp)
- `<p>` — parágrafos — [W3Schools](https://www.w3schools.com/html/html_paragraphs.asp)
- `<img>` com os atributos `src` e `alt` — [W3Schools](https://www.w3schools.com/html/html_images.asp)
- `<a>` com `href`, `mailto:` e `target="_blank"` — [W3Schools](https://www.w3schools.com/html/html_links.asp)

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

1. Escreva seu nome em um `<h1>` e sua profissão (ou o que você estuda) em um `<h2>`.
2. Adicione uma foto com `<img>`. Pode ser sua ou qualquer imagem da internet. Não esqueça do `alt`.
3. Escreva um parágrafo curto se apresentando.
4. Crie um link de e-mail usando `href="mailto:seu@email.com"`.
5. Crie links para o seu GitHub e LinkedIn (ou qualquer outro site) que abram em uma nova aba.

## Checklist

- [ ] A aba do navegador mostra um título
- [ ] A imagem tem um texto `alt` descrevendo o que ela mostra
- [ ] Existem pelo menos 3 links
- [ ] Os links externos abrem em uma nova aba

## Desafio extra

Adicione um link de telefone usando `href="tel:+5511999999999"` e teste no celular.

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
