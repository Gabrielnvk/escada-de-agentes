---
name: radar-semanal
description: Radar semanal de concorrentes e notícias do setor — busca na web o que saiu nos últimos 7 dias sobre uma lista de empresas e temas, acrescenta só o que é novo numa planilha (uma linha por item, com ID) e manda um resumo de 5 linhas. Use quando pedirem "roda o radar", "o que os concorrentes fizeram esta semana" ou numa tarefa agendada semanal.
---

# Radar semanal

## Configuração (edite uma vez)

- **Empresas a vigiar:** <Concorrente A>, <Concorrente B>, <Concorrente C>
- **Temas:** <ex.: preço, lançamento, contratação de executivo, rodada de investimento>
- **Planilha:** <link da planilha "Radar">, aba `itens`

## A planilha

Colunas, nesta ordem:

| id | data | empresa | o_que_aconteceu | fonte_url | relevancia |
|---|---|---|---|---|---|

- `id` é o próprio `fonte_url`. É ele que impede duplicata.
- Esta rotina é a **única** que escreve na aba `itens`. Ninguém edita linhas à mão.
- Só acrescenta linhas no fim. Nunca apaga nem reescreve linha existente.

## Passos

1. Leia a coluna `id` da planilha inteira.
2. Para cada empresa e tema, busque notícias e publicações dos últimos 7 dias.
   Só fontes com data e link.
3. Descarte o que já tem `id` na planilha e o que não tem data.
4. Para cada item novo, acrescente uma linha. `relevancia` é `alta`, `media` ou `baixa`,
   com base nos temas da configuração.
5. Responda com um resumo de no máximo 5 linhas: os itens de relevância alta primeiro,
   cada um com o link. Se não houver nada novo, diga só "Nada novo esta semana."

## Nunca

- Nunca invente um item sem link verificável.
- Nunca apague, ordene ou reescreva linhas da planilha.
- Nunca entre em contato com ninguém. A rotina só lê a web e escreve na planilha.
