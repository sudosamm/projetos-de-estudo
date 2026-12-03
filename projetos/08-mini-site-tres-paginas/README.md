# 08 — Mini Site de 3 Páginas

**Parte 1 — Apenas HTML**

## A ideia

Um site pequeno de uma cafeteria, loja ou banda fictícia com três páginas (Início, Sobre e Contato), navegando entre elas por um menu.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Vários arquivos HTML no mesmo projeto — [W3Schools](https://www.w3schools.com/html/html_filepaths.asp)
- Links relativos entre páginas (`href="sobre.html"`) — [W3Schools](https://www.w3schools.com/html/html_links.asp)
- `<nav>` — menu de navegação — [W3Schools](https://www.w3schools.com/tags/tag_nav.asp)
- `<a href="#">` e links para o topo — [W3Schools](https://www.w3schools.com/html/html_links_bookmarks.asp)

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

1. Crie três arquivos: `index.html`, `sobre.html` e `contato.html`.
2. Coloque o mesmo menu (`<nav>` com uma lista de links) no topo das três páginas.
3. Na página **Início**, apresente o negócio com um título, uma imagem e um texto.
4. Na página **Sobre**, conte a história do lugar.
5. Na página **Contato**, coloque endereço, telefone e horário de funcionamento.

## Checklist

- [ ] É possível ir de qualquer página para qualquer outra
- [ ] Cada página tem um `<title>` diferente
- [ ] Nenhum link está quebrado

## Desafio extra

Crie uma subpasta `produtos/` com uma página dentro e faça os links funcionarem nos dois sentidos usando `../`. Referência: [W3Schools](https://www.w3schools.com/html/html_filepaths.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
