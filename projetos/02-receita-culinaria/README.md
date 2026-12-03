# 02 — Receita Culinária

**Parte 1 — Apenas HTML**

## A ideia

Uma página com a sua receita favorita: nome do prato, foto, ingredientes, modo de preparo e algumas informações extras.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<h1>`, `<h2>` e `<h3>` — hierarquia de títulos — [W3Schools](https://www.w3schools.com/html/html_headings.asp)
- `<ul>` e `<li>` — lista sem ordem (ingredientes) — [W3Schools](https://www.w3schools.com/html/html_lists_unordered.asp)
- `<ol>` e `<li>` — lista numerada (modo de preparo) — [W3Schools](https://www.w3schools.com/html/html_lists_ordered.asp)
- `<img>` — foto do prato — [W3Schools](https://www.w3schools.com/html/html_images.asp)
- `<strong>` e `<em>` — destaque e ênfase — [W3Schools](https://www.w3schools.com/html/html_formatting.asp)
- `<hr>` — linha separando as seções — [W3Schools](https://www.w3schools.com/tags/tag_hr.asp)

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

1. Coloque o nome da receita no `<h1>` e uma foto logo abaixo.
2. Escreva um parágrafo com tempo de preparo e rendimento, usando `<strong>` para os números.
3. Crie a seção **Ingredientes** com um `<h2>` e uma lista `<ul>`.
4. Crie a seção **Modo de preparo** com um `<h2>` e uma lista `<ol>`.
5. Separe as seções com `<hr>`.

## Checklist

- [ ] Ingredientes estão em uma lista sem ordem
- [ ] Passos estão em uma lista numerada
- [ ] Tempo e rendimento estão destacados
- [ ] Só existe um `<h1>` na página

## Desafio extra

Adicione uma seção de dicas usando `<details>` e `<summary>` — ela abre e fecha ao clicar, sem nenhum CSS. Referência: [W3Schools](https://www.w3schools.com/tags/tag_details.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
