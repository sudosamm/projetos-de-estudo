# 05 — Horário Escolar

**Parte 1 — Apenas HTML**

## A ideia

Uma tabela com o seu horário semanal de aulas ou a sua rotina de estudos.

## O que você vai usar

Cada item tem um link para a explicação no W3Schools. Leia antes de começar ou volte nele quando tiver dúvida.

- `<table>`, `<tr>`, `<th>` e `<td>` — [W3Schools](https://www.w3schools.com/html/html_tables.asp)
- `<caption>` — título da tabela — [W3Schools](https://www.w3schools.com/tags/tag_caption.asp)
- `<thead>`, `<tbody>` e `<tfoot>` — partes da tabela — [W3Schools](https://www.w3schools.com/tags/tag_thead.asp)
- `colspan` e `rowspan` — células que ocupam mais de uma coluna ou linha — [W3Schools](https://www.w3schools.com/html/html_table_colspan_rowspan.asp)
- `scope` nos `<th>` — ajuda leitores de tela — [W3Schools](https://www.w3schools.com/tags/att_th_scope.asp)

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

1. Crie a tabela com um `<caption>` como título.
2. No `<thead>`, coloque uma coluna para o horário e uma para cada dia da semana.
3. No `<tbody>`, crie uma linha para cada horário.
4. Crie uma linha de **Intervalo** que ocupe a largura inteira usando `colspan`.
5. Faça uma **aula dupla** ocupando dois horários usando `rowspan`.

## Checklist

- [ ] A tabela tem título
- [ ] Cabeçalhos usam `<th>` e dados usam `<td>`
- [ ] Existe pelo menos um `colspan` e um `rowspan`

## Desafio extra

Crie uma segunda tabela com suas notas por matéria e mostre a média no `<tfoot>`. Referência: [W3Schools](https://www.w3schools.com/tags/tag_tfoot.asp).

## Terminou?

Tire um print da página e salve nesta pasta com o nome **`print.png`**. Ele aparece automaticamente no card deste projeto na página principal do repositório.
