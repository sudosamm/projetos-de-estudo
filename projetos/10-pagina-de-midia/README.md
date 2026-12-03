# 10 — Página de Mídia

**Parte 1 — Apenas HTML**

## A ideia

Uma página sobre seu artista, banda ou lugar favorito, com vídeo, áudio e um mapa incorporados.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<iframe>` — incorporar outra página, como um mapa do Google Maps — [W3Schools](https://www.w3schools.com/html/html_iframe.asp)
- Vídeos do YouTube incorporados com `<iframe>` — [W3Schools](https://www.w3schools.com/html/html_youtube.asp)
- `<video>` com `controls`, `poster` e `<source>` — [W3Schools](https://www.w3schools.com/html/html5_video.asp)
- `<audio>` com `controls` e `<source>` — [W3Schools](https://www.w3schools.com/html/html5_audio.asp)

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

1. Escreva uma apresentação curta sobre o artista ou lugar.
2. No YouTube, clique em **Compartilhar → Incorporar** e cole o código do `<iframe>` na página.
3. Baixe um arquivo de áudio curto (existem vários livres em sites como freesound.org) e coloque com `<audio controls>`.
4. No Google Maps, procure um local, clique em **Compartilhar → Incorporar um mapa** e cole o `<iframe>`.
5. Coloque um título `<h2>` antes de cada mídia.

## Checklist

- [ ] O vídeo do YouTube toca dentro da página
- [ ] O áudio tem botões de controle
- [ ] O mapa aparece e pode ser movido

## Desafio extra

Adicione um vídeo local com `<video>` usando `muted`, `loop` e `autoplay` e descubra por que o `autoplay` costuma exigir `muted`. Referência: [W3Schools](https://www.w3schools.com/html/html5_video.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
