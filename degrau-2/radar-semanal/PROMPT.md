# Prompt para construir ao vivo — Degrau 2

Cole no Claude Cowork em **Agendados → Create with Claude**. No ChatGPT use Tasks; no Gemini,
Scheduled actions.

```
Toda segunda às 8h, quero um radar dos concorrentes <A>, <B> e <C> sobre <preço, lançamentos, contratações, rodadas>.

- Busque o que saiu nos últimos 7 dias. Só itens com data e link.
- Grave cada item novo numa planilha com as colunas: id, data, empresa, o_que_aconteceu, fonte_url, relevancia.
- O id é o link. Antes de gravar, leia a coluna id e pule o que já existe.
- Só acrescente linhas no fim. Nunca apague nem reescreva.
- No fim, me mande um resumo de 5 linhas, os de relevância alta primeiro. Se não houver nada novo, diga "Nada novo esta semana".
- Não entre em contato com ninguém.
```

**O que observar:** rode duas vezes seguidas. A segunda não pode duplicar linha. É isso que a
coluna `id` compra, e é o que separa uma rotina confiável de uma que vira lixo em um mês.

**Se travar ao vivo:** use o [`SKILL.md`](SKILL.md) pronto desta pasta.
