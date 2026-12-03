# 13 — Coleção de Botões

**Parte 2 — HTML + CSS**

## A ideia

Uma página-vitrine com vários estilos de botão (primário, secundário, contorno, arredondado, desabilitado) que reagem ao mouse.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- Pseudo-classes `:hover`, `:active`, `:focus` e `:disabled` — [W3Schools](https://www.w3schools.com/css/css_pseudo_classes.asp)
- `transition` — animação suave entre estados — [W3Schools](https://www.w3schools.com/css/css3_transitions.asp)
- `transform` com `scale()` e `translateY()` — [W3Schools](https://www.w3schools.com/css/css3_2dtransforms.asp)
- `cursor`, `opacity` — [W3Schools](https://www.w3schools.com/css/css3_buttons.asp)
- Várias classes no mesmo elemento (`class="btn btn-primario"`) — [W3Schools](https://www.w3schools.com/html/html_classes.asp)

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

1. Crie uma classe base `.btn` com `padding`, `border`, `border-radius`, `font-size` e `cursor: pointer`.
2. Crie as variações `.btn-primario`, `.btn-secundario` e `.btn-contorno`, mudando só as cores.
3. Mude a cor no `:hover` e adicione `transition: 0.2s` na classe base.
4. Faça o botão "afundar" ao clicar usando `:active` e `transform: translateY(2px)`.
5. Crie um botão `disabled` com `opacity: 0.5` e `cursor: not-allowed`.

## Checklist

- [ ] Todos os botões mudam ao passar o mouse
- [ ] A mudança é suave, não instantânea
- [ ] O botão desabilitado parece desabilitado
- [ ] Usando Tab no teclado, dá para ver qual botão está em foco

## Desafio extra

Crie um botão de "carregando" com um círculo girando usando `@keyframes` e `animation`. Referência: [W3Schools](https://www.w3schools.com/css/css3_animations.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
