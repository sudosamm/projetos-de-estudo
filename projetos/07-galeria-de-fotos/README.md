# 07 — Galeria de Fotos

**Parte 1 — Apenas HTML**

## A ideia

Uma galeria com fotos de um tema que você goste (viagens, animais, lugares, comida), com legenda em cada imagem.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<img>` com `src`, `alt`, `width` e `height` — [W3Schools](https://www.w3schools.com/html/html_images.asp)
- Caminhos relativos (`imagens/foto1.jpg`) — [W3Schools](https://www.w3schools.com/html/html_filepaths.asp)
- `<figure>` e `<figcaption>` — imagem com legenda — [W3Schools](https://www.w3schools.com/tags/tag_figcaption.asp)
- Imagem como link (`<a>` com uma `<img>` dentro) — [W3Schools](https://www.w3schools.com/html/html_links.asp)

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

1. Crie uma pasta `imagens/` dentro desta pasta e salve pelo menos 6 fotos nela.
2. Para cada foto, use um `<figure>` com a `<img>` e um `<figcaption>`.
3. Defina um `width` para as imagens não ficarem gigantes.
4. Faça cada imagem ser um link que abre a foto em tamanho original em uma nova aba.

## Checklist

- [ ] Todas as imagens carregam (nenhum ícone de imagem quebrada)
- [ ] Todas as imagens têm `alt`
- [ ] Todas as imagens têm legenda

## Desafio extra

Adicione duas fotos usando o endereço da internet (URL completa) e escreva um parágrafo explicando a diferença entre caminho relativo e absoluto. Referência: [W3Schools](https://www.w3schools.com/html/html_filepaths.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
