# 06 — Formulário de Cadastro

**Parte 1 — Apenas HTML**

## A ideia

Um formulário de inscrição para um curso fictício. Ele não envia os dados para lugar nenhum (isso precisaria de um servidor): o objetivo é montar a estrutura correta.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<form>`, `<label>` (com `for`) e `<button>` — [W3Schools](https://www.w3schools.com/html/html_forms.asp)
- `<input>` com os tipos `text`, `email`, `password`, `tel`, `date`, `number`, `radio` e `checkbox` — [W3Schools](https://www.w3schools.com/html/html_form_input_types.asp)
- `<select>` e `<option>` — lista de opções — [W3Schools](https://www.w3schools.com/tags/tag_select.asp)
- `<textarea>` — texto longo — [W3Schools](https://www.w3schools.com/tags/tag_textarea.asp)
- `<fieldset>` e `<legend>` — agrupar campos — [W3Schools](https://www.w3schools.com/tags/tag_fieldset.asp)
- Atributos `name`, `placeholder`, `required`, `min` e `max` — [W3Schools](https://www.w3schools.com/html/html_form_attributes.asp)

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

1. Agrupe **Dados pessoais** (nome, e-mail, telefone, nascimento) em um `<fieldset>`.
2. Ligue cada `<label>` ao seu campo: o `for` do label deve ser igual ao `id` do input.
3. Crie a escolha de **turno** (manhã, tarde, noite) com `radio`. Todos devem ter o mesmo `name`.
4. Crie a lista de **interesses** com `checkbox`.
5. Adicione um `<select>` para escolher o curso e um `<textarea>` para observações.
6. Marque os campos obrigatórios com `required` e teste clicando em enviar com tudo vazio.

## Checklist

- [ ] Clicar no texto do label seleciona o campo
- [ ] Só é possível escolher um turno
- [ ] O navegador avisa quando um campo obrigatório está vazio
- [ ] O campo de e-mail recusa um texto sem `@`

## Desafio extra

Adicione um `<input type="range">` para o nível de experiência e um `<datalist>` com sugestões de cidades. Referência: [W3Schools](https://www.w3schools.com/tags/tag_datalist.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
